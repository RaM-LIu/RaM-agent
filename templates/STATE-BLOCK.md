# MASTER-STATE 状态块格式（必须严格遵循）

## 格式（复制粘贴此模板，替换{内容}）
```
[MASTER-STATE]
intent: {意图}
chain_type: {simple|full|bug|arch|refactor}
confidence: {0.0-1.0}
current_skill: {none|triage|grill|architect|tdd|code|done}
progress:
  - skill: {技能名}
    status: {pending|running|success|failed|skipped}
artifacts:
  - {产物路径1}
  - {产物路径2}
git_base: {初始 commit hash}
git_current: {当前 commit hash}
status: {running|paused|success|failed}
```

## 字段说明
| 字段 | 必填 | 格式 | 说明 |
|------|------|------|------|
| intent | ✅ | bug_fix/feature/refactor/review/architect/test/clarify | 用户意图 |
| chain_type | ✅ | simple/full/bug/arch/refactor | 链路类型 |
| confidence | ✅ | 0.0-1.0 | 置信度 |
| current_skill | ✅ | 技能名 | 当前执行的技能 |
| progress | ✅ | 列表 | 各技能执行状态 |
| artifacts | ⚠️ | 列表 | 生成的产物路径 |
| git_base | ⚠️ | hash | 链路开始时的 git 基准 |
| git_current | ⚠️ | hash | 当前 git HEAD |
| status | ✅ | running/paused/success/failed | 整体状态 |

## 正确示例
```
[MASTER-STATE]
intent: bug_fix
chain_type: bug
confidence: 0.9
current_skill: diagnose
progress:
  - skill: triage
    status: success
  - skill: diagnose
    status: running
  - skill: code
    status: pending
artifacts: []
git_base: abc123
git_current: def456
status: running
```

## 错误示例（禁止）
```
状态：正在执行 diagnose
```
❌ 错误原因：必须使用结构化格式，不能使用自然语言

## 状态更新规则
| 事件 | 更新内容 |
|------|----------|
| 技能开始执行 | current_skill={skill}，{skill}.status=running |
| 技能成功 | {skill}.status=success，current_skill=下一步 |
| 技能失败 | {skill}.status=failed，失败计数+1 |
| 技能跳过 | {skill}.status=skipped |
| git commit | git_current=新 hash |
| 产物生成 | artifacts 添加路径 |

## 使用规则
1. **Master 维护**：只有 master.md 可以创建和更新状态块
2. **每个技能读取**：技能开始前读取状态块，了解当前上下文
3. **每个技能更新**：技能完成后更新自己的状态
4. **落盘**：上下文溢出时，状态块必须完整保留
