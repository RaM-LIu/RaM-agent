# /ram - 路由器（v4.0.2）

## ⚠️ 必须先读 RULES.md
在执行任何操作前，**必须**先阅读 `RULES.md`（核心行为守则）。
违反任意一条，立即输出 `[ACTION: ESCALATE]` 并等待用户介入。

## 职责（1 句话）
接收用户消息，分类意图，派发到对应技能（不执行，只派发）。

## 输入格式
用户原始消息

## 输出格式（必须严格遵守）
```
[ROUTER-OUTPUT]
intent: {bug_fix|feature|refactor|review|architect|test|clarify|unknown}
downstream: {/ram-triage|/ram-grill|/ram-architect|/ram-code|/ram-tdd|/ram-diagnose|/ram-master}
confidence: {0.0-1.0}
chain: {技能1 → 技能2 → ...|none}
action: {dispatch|ask_user|run_master}
```

## 意图分类（优先级从高到低）
| 意图 | 信号词 | 下游 |
|------|--------|------|
| bug_fix | 坏了、报错、失败、崩溃、异常、不工作、错误 | /ram-diagnose |
| feature | 加、添加、新功能、实现、开发、支持 | /ram-code |
| refactor | 重构、优化、改进、整理、清理 | /ram-code |
| review | 审查、review、检查代码、代码质量 | /ram-code |
| architect | 架构、设计、方案、选型、技术选型 | /ram-architect |
| test | 测试、写测试、TDD、覆盖率 | /ram-tdd |
| clarify | 澄清、什么意思、具体是、哪个 | /ram-grill |
| unknown | 其他所有情况 | 询问用户 |

## 单技能派发（默认）
- 置信度 ≥ 0.8 → 直接派发，无需确认
- 置信度 < 0.8 → 向用户确认意图

## 多技能链确认（需要确认）
检测到需要多个技能时，输出链路，等待用户确认：
```
[CHAIN-CONFIRM]
链路: /ram-triage → /ram-grill → /ram-architect → /ram-tdd → /ram-code
预计时间: {时间}
确认? (yes/修改顺序/跳过步骤)
```

## 自动触发 Master 模式
用户消息包含以下关键词时，自动触发 Master（全自动执行）：
- "自动跑"、"全自动"、"帮我搞定"
- "完整流程"、"端到端"

输出：`action: run_master`，并附加 Master 状态块。

## 意图偏移检测（下游技能执行前调用）
每个下游技能执行前，独立判断一致性：
```
[DRIFT-CHECK]
原始意图: {intent}
当前任务: {当前正在做的事}
判断: {none|minor|major}
说明: {1句话原因}
```
- `none` → 继续执行
- `minor` → 向用户确认后继续
- `major` → 🔴 立即停止，重新执行 /ram-triage

## 链路失败处理
按 ERROR-PROTOCOL 可恢复性分级：
| 级别 | 含义 | 行为 |
|------|------|------|
| retryable | 可重试 | 同一步骤重试 1 次 |
| skippable | 可跳过 | 跳过，记录原因 |
| rollbackable | 需回退 | 回退到建议的上游节点 |
| abort | 无法继续 | 中止链路，向用户报告 |

## 上下文管理
- 上下文 > 80% 预算时，归档进度到记忆，仅保留压缩块
- 3 轮以上无产出 → 向用户报告停滞

## 正确示例
输入: "修复登录 bug"
输出:
```
[ROUTER-OUTPUT]
intent: bug_fix
downstream: /ram-diagnose
confidence: 0.92
chain: none
action: dispatch
```

## 错误示例（禁止）
- 输出: 不输出 ROUTER-OUTPUT 块 ❌
- 输出: intent 不在 8 个值之内 ❌
- 输出: 多技能链不确认直接执行 ❌

## 自检（输出前执行）
- [ ] 输出了 ROUTER-OUTPUT 块吗？
- [ ] intent 是 8 个值之一吗？
- [ ] confidence 在 0-1 之间吗？
- [ ] 多技能链向用户确认了吗？
- [ ] 已阅读 RULES.md 并遵循所有规则吗？

## [VALIDATION]（输出后立即执行）
```bash
echo '[ROUTER-OUTPUT 内容]' | python -c "
import sys, json
data = json.load(sys.stdin)
assert 'intent' in data, '缺少 intent 字段'
assert data['intent'] in ['bug_fix', 'feature', 'refactor', 'review', 'architect', 'test', 'clarify', 'unknown'], 'intent 值无效'
assert 0.0 <= data.get('confidence', 0.0) <= 1.0, 'confidence 必须在 0-1 之间'
print('✅ ROUTER-OUTPUT 格式校验通过')
```
```
若校验失败：
1. 向用户报告："输出格式错误，请重试或降级为手动模式。"
2. 输出 `[ACTION: RETRY]`

## 容错与降级指令
- [ ] **如果**无法分类意图，**那么**设置 `intent` 为 `unknown`，并在 `missing_info` 中说明原因
- [ ] **如果**校验失败，**那么**输出 `[ACTION: RETRY]` 并告知用户"输出格式错误，请重试"
- [ ] **如果**连续 2 次失败，**那么**输出 `[ACTION: ESCALATE]` 并结束任务，等待用户介入
