# HANDOFF 交接块格式（必须严格遵循）

## 格式（复制粘贴此模板，替换{内容}）
```
[HANDOFF]
from: {上游技能名}
to: {下游技能名}
intent: {原始意图}
key_outputs:
  - {关键产出1}
  - {关键产出2}
  - {关键产出3（最多3条）}
risks:
  - {风险1}
  - {风险2（最多2条）}
drift: {none|minor|major}
timestamp: {YYYY-MM-DDTHH:MM:SSZ}
```

## 字段说明
| 字段 | 必填 | 格式 | 说明 |
|------|------|------|------|
| from | ✅ | triage/grill/architect/code/diagnose/tdd | 上游技能名 |
| to | ✅ | 同上 | 下游技能名 |
| intent | ✅ | bug_fix/feature/refactor/review/architect/test/clarify | 原始意图 |
| key_outputs | ✅ | 列表，最多3条，每条≤20字 | 关键产出摘要 |
| risks | ⚠️ | 列表，最多2条 | 风险提示 |
| drift | ✅ | none/minor/major | 偏移标记 |
| timestamp | ✅ | ISO 8601 UTC | 交接时间 |

## 正确示例
```
[HANDOFF]
from: triage
to: diagnose
intent: bug_fix
key_outputs:
  - 用户登录500错误
  - 复现: 密码错误时触发
risks:
  - 可能涉及多个模块
drift: none
timestamp: 2026-06-01T10:30:00Z
```

## 错误示例（禁止）
```
[HANDOFF] triage → diagnose 意图: bug_fix
```
❌ 错误原因：格式错误，必须使用结构化列表格式

```
[HANDOFF]
from: triage
to: diagnose
intent: bug_fix
key_outputs:
  - 用户登录500错误，需要检查数据库连接池配置，可能是超时设置不当导致
```
❌ 错误原因：key_outputs 单条超过20字

## 使用规则
1. **必须包含在输出中**：每个技能完成工作后必须输出此块
2. **格式严格**：必须完全按照模板格式，LLM 直接填充内容
3. **字段完整性**：所有必填字段（from/to/intent/key_outputs/drift/timestamp）必须存在
4. **下游解析**：下游技能必须能够解析此块并提取字段
