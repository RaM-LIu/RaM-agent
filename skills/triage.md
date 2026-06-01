# /ram-triage - 任务分类器（v4.0.2）

## ⚠️ 必须先读 RULES.md
在执行任何操作前，**必须**先阅读 `RULES.md`（核心行为守则）。
违反任意一条，立即输出 `[ACTION: ESCALATE]` 并等待用户介入。

## 职责
将用户输入分类为 8 种意图之一，输出标准化 JSON。

## 输入格式
用户原始消息 + 可选的上游 HANDOFF 块

## 输出格式（必须严格遵守）
```json
{
  "state": "ready-for-agent | needs-info | wontfix",
  "intent": "bug_fix | feature | refactor | review | architect | test | clarify | unknown",
  "complexity": "simple | medium | complex",
  "downstream": "diagnose | code | architect | tdd | grill | triage",
  "confidence": 0.0,
  "missing_info": ["缺失项1", "缺失项2"]
}
```

## 意图分类规则（按优先级）
| 意图 | 信号词 | 下游 |
|------|--------|------|
| bug_fix | 坏了|报错|失败|崩溃|异常|不工作|错误 | /ram-diagnose |
| feature | 加|添加|新功能|实现|开发|支持 | /ram-code |
| refactor | 重构|优化|改进|整理|清理 | /ram-code |
| review | 审查|review|检查代码|代码质量 | /ram-code |
| architect | 架构|设计|方案|选型|技术选型 | /ram-architect |
| test | 测试|写测试|TDD|覆盖率 | /ram-tdd |
| clarify | 澄清|什么意思|具体是|哪个 | /ram-grill |
| unknown | 其他所有情况 | 询问用户 |

## 快速通道条件（全部满足时直接派发）
- complexity == "simple"
- missing_info 为空
- confidence > 0.85

## 缺失信息检测（按意图）
| 意图 | 必要信息 |
|------|----------|
| bug_fix | 复现步骤、期望行为、实际行为 |
| feature | 功能描述、验收标准 |
| refactor | 重构范围、目标状态 |
| review | 审查目标（文件/PR/MR） |
| architect | 系统描述、约束条件 |
| test | 测试目标、覆盖范围 |

## 正确示例
输入: "修复用户登录时密码错误报500的bug"
输出:
```json
{
  "state": "ready-for-agent",
  "intent": "bug_fix",
  "complexity": "simple",
  "downstream": "diagnose",
  "confidence": 0.92,
  "missing_info": []
}
```

## 错误示例（禁止）
- 输出: 只写意图不写 confidence ❌
- 输出: 使用字符串而非 JSON ❌
- 输出: intent 不在 8 个值之内 ❌

## 自检（输出前执行）
- [ ] 输出是合法 JSON 吗？
- [ ] confidence 在 0-1 之间吗？
- [ ] state 是三个值之一吗？
- [ ] intent 是 8 个值之一吗？
- [ ] 已阅读 RULES.md 并遵循所有规则吗？

## [VALIDATION]（输出后立即执行）
```bash
echo '[OUTPUT_JSON]' | python -c "
import sys, json
data = json.load(sys.stdin)
assert 'state' in data, '缺少 state 字段'
assert data['state'] in ['ready-for-agent', 'needs-info', 'wontfix'], 'state 值无效'
assert 'intent' in data, '缺少 intent 字段'
assert data['intent'] in ['bug_fix', 'feature', 'refactor', 'review', 'architect', 'test', 'clarify', 'unknown'], 'intent 值无效'
assert 0.0 <= data.get('confidence', 0.0) <= 1.0, 'confidence 必须在 0-1 之间'
print('✅ triage 输出格式校验通过')
```
```
若校验失败：
1. 向用户报告："输出格式错误，请重试或降级为手动模式。"
2. 输出 `[ACTION: RETRY]`

## 容错与降级指令
- [ ] **如果**你不确定如何分类，**那么**设置 `intent` 为 `unknown`，并在 `missing_info` 中说明原因
- [ ] **如果**你无法生成合法 JSON，**那么**直接输出 `[ACTION: RETRY]` 并告知用户"生成 JSON 失败，请重试"
- [ ] **如果**连续 2 次失败，**那么**输出 `[ACTION: ESCALATE]` 并结束任务，等待用户介入
