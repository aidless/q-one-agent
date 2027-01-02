# 五问审计 — q-one-agent（fq-a17，2026-12-05 00:20–00:40，HEAD 41ab504）

前置事实（都实测过）：本机是裸 clone，**未装包**（`python3 -m unittest discover -s tests` → `ModuleNotFoundError: No module named 'qone_agent'`），下面所有命令均带 `PYTHONPATH=src`；工作树有**他人在途改动**（`M src/qone_agent/runtime.py` +38/-5、`M tests/test_runtime.py` +46，新增 provider `local`），本轮对该两文件只读、未改一行；本轮唯一改动是 `src/qone_agent/cli.py` +4 行。

## 1. 性能 ×100 —— 不采纳（无可压热路径）

实测（`/tmp/qo_t.py`，n=7/50 中位）：

| 项 | 数值 | 命令 |
|---|---|---|
| `AgentEngine.recommend` | **0.026 ms**/次（n=50） | 进程内循环 |
| CLI `recommend` handler | 1.08 ms（n=20） | `main([...])` 进程内 |
| 模块导入（cli+engine+contracts+evidence） | **32 ms** | `python3 -X importtime` |
| 空解释器 | 56.3 ms | `python3 -c pass` |
| `python3 -m qone_agent.cli providers`（整进程） | 101.6 ms | `/usr/bin/time` |

- 默认路径**根本不导入 httpx**（`-X importtime` 输出无 `httpx` 行），可懒加载项为零。
- 真成本在模型：`runtime.py:149` `httpx.Client(timeout=120)`、`runtime.py:94` laya 子进程 `timeout=150`，仓库侧无热路径、无 O(n²)。
- 裁决：**不采纳**。10×/100× 在本仓库不成立；已测到的全部可压空间（导入 32 ms）都在解释器噪声量级。任何"性能优化"只能靠换模型/减 token，不属代码优化。

## 2. 删一半代码、功能不变 —— 不采纳

`src/` 594 行（runtime 170 / contracts 147 / cli 71 / engine 41 / evidence 40 / laya_worker 33 / providers/base+rule 62），tests 112，eval 160。

- 没有重复实现：`engine.recommend` 与 `runtime.run_model` 是两条不同产物（前者出 9 键 schema 形状，后者出裸 provider 输出），`public_context`（`runtime.py:27-31`，白名单 9 键）与 `local_context`（`evidence.py:33`，合成 bundle）语义不同，不能合并。
- 能删的只剩适配器分支（laya/ollama/cloud/local 四路）与契约校验，都是功能本体，删了就是「缩功能凑数」——按题面约束作废。
- 裁决：**不采纳**，理由是可删代码 = 功能本体，无冗余结构。

## 3. 边界与漏洞 —— 采纳（2 条真缺陷 + 1 条已修）

### 3.1 契约漂移：`run_model` 输出缺 2 个 schema 必填键（最有价值）

`schemas/recommendation.schema.json:6` required = `decision_id, option_id, confidence, rationale, source, gate_reasons, requires_human, auto_eligible`（8 键）；`runtime._validated`（`src/qone_agent/runtime.py:66-79`）只返回 7 键，缺 **`decision_id`** 与 **`gate_reasons`**。

复现（MockTransport 走完 `run_model`，不联网）：

```text
run_model keys      : ['auto_eligible', 'confidence', 'option_id', 'rationale', 'requires_human', 'source', 'success_probability']
schema required     : ['auto_eligible', 'confidence', 'decision_id', 'gate_reasons', 'option_id', 'rationale', 'requires_human', 'source']
MISSING vs schema   : ['decision_id', 'gate_reasons']
```

影响：README:20「Recommendation contract…JSON output is the contract」与「send the recommendation payload to `recommendation_made`」对 runtime 路径不成立——按 schema 校验的消费者会拒收。q-one-core 侧是**容错**的（`q-one-core/src/qone_core/service.py:53` 自己 `result.update(decision_id=…, gate_reasons=…)`，`models.py:126` 用 `raw.get("gate_reasons", [])`），所以不是线上事故，是**契约声明与实现不一致**。

未改原因：补 `gate_reasons` 要先定「runtime 路径的 gate 语义」（现在由 core 算），属设计决定，不是几行能顺手定的。

### 3.2 NaN/Infinity 成本通过校验，并被当成"最低成本"

`contracts.py:36-37` 只查 `cost < 0`；NaN 与任何数比较都为 False → 通过；`Infinity` 同理。实测 `[a: NaN, b: 2.0]`：

```text
selected: a | rationale: Selected the option with the lowest declared expected cost.
```

即**依据是假的**（NaN 不是成本），而 `rationale` 是写给用户看的。未改（2 行可修，见待办 2）。

### 3.3 `python3 -m qone_agent.cli` 静默 exit 0 —— 已修

`cli.py` 无 `__main__` 守卫：`PYTHONPATH=src python3 -m qone_agent.cli providers` → 无输出、`rc=0`。裸 clone（正是本机状态）没有 console script，这是唯一可用入口，等于 CLI 不可用。修法 `cli.py:70-71`：

```python
if __name__ == "__main__":  # bare clone has no console script: PYTHONPATH=src python3 -m qone_agent.cli ...
    raise SystemExit(main())
```

修后 `providers` → `cost-heuristic-v0.1`；`recommend` 输出与 README:44-62 的 Captured output 逐字段一致（`decision_id=meeting`、`confidence=0.55`、`gate_reasons=[low_confidence, insufficient_personal_calibration]`）。

### 3.4 查过但未命中的边界（省复审）

- `is_loopback`（`runtime.py:23-24`）只认 `localhost/127.0.0.1/::1`：`http://localhost@evil` → hostname=`evil.com` 非 loopback；`http://2130706433`（十进制 127.0.0.1）同样非 loopback → 走「HTTPS + 远程确认」双闸，保守安全。
- `public_context` 白名单不含 `events`/`baseline`（eval RT-01 断言 9 键，`tests/test_runtime.py:102`）。
- `rationale[:6000]`（`runtime.py:78`）静默截断、`response.json()` 无响应体上限——本地模型场景低危，记录不修。
- 裸 clone 的 README:102 命令不可用（`ModuleNotFoundError`）；`Makefile` 已记录正确形态与原因，README 未同步。

## 4. 假设无限时间重审方案 —— 采纳（结论：问题在"两个产物共用一个名字"）

- **合并成单一 recommend 产物**：`engine` 出 `Recommendation.to_dict()`（9 键，符合 schema），`runtime` 出 7 键裸 dict。无限时间下应只留一个产出函数（runtime 复用 `make_recommendation`，把 dict→`DecisionContext` 转换收进去），schema 只描述这一个产物——3.1 的漂移从结构上消失。
- **契约层零直接单测**：9 个 test 全在 `class AdapterTests`（`tests/test_runtime.py:14-106`），只 `from qone_agent.runtime import …`。`contracts.py`/`policy.py`/`engine.py`/`cli.py` 只能靠 eval 的 SC/DOC/TK 间接覆盖。重构前这是最大风险面。
- **数字单一事实源**：README 7 与 9 双口径（见 5），根因是"在途实现"与"已发布"混写。

## 5. 顶级工程师打磨一遍 —— 部分采纳

- 已做：`cli.py` 加 `__main__` 守卫（+4 行，不碰测试口径，TK-01 仍 9/20 → 20/20）。
- 未做（按性价比排序，见待办）：README 数字双口径、README:102 命令补 `PYTHONPATH=src`、NaN 成本、runtime schema 漂移。

## 验证（本机原文）

```text
$ PYTHONPATH=src python3 -m unittest discover -s tests
Ran 9 tests in 0.023s
OK
$ python3 eval/run_cases.py
[PASS] TK-01 tests/declared-count: 9
20/20 cases passed
$ python3 -m py_compile src/qone_agent/cli.py
compile-ok
```

改动 sha256 前 12 位：`src/qone_agent/cli.py` = `81d3ff446d6b`（`git diff --stat` = 1 file, +4）。未 commit：工作树同时有他人在途改动（见文首），按 AGENTS.md 13 只提交自己的文件也要逐行读 staged diff，本轮无提交需求，改动留在工作树并由本文档记录。

## 待办

1. **runtime 输出补 `decision_id` + `gate_reasons`**（先定 gate 语义；这是唯一"对外声明不成立"的项）。
2. **`Option.from_dict` 拒 NaN/Infinity**（`contracts.py:36` 加 `math.isfinite`）+ 1 条反证测试（可新建 `tests/test_contracts.py`：TK-01 只数 `tests/test_runtime.py`，新文件不破坏 9）。
3. README.md:64 与 README.zh-CN.md:64 的 `7 passed` vs README.md:96 的 `9 passed` 二选一（以提交在途改动后工作树 9 为准时，需同步 README.zh-CN.md；若先提交 HEAD=7 则改回 7）。
4. README.md:102 的裸 clone 命令补 `PYTHONPATH=src`（Makefile 已是正确形态）。
5. 契约层三条直接单测（contracts 边界、policy 门限 0.70/20、engine 未知 provider）。
