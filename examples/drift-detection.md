# 意图偏移检测（Drift Detection）示例

## 机制说明

每个下游技能执行前，独立判断当前任务是否与原始意图一致。

**判断结果**：
- `none` - 一致
- `minor` - 轻微偏离（需要确认）
- `major` - 严重偏离（必须重新 triage）

---

## 示例 1：无偏移（drift = none）
**原始意图**（triage 分类）：`bug_fix`（修复登录 500 错误）

**当前任务**（diagnose 执行前）："定位登录 500 错误的根因"

**判断**：
```
[DRIFT-CHECK]
原始意图: bug_fix
当前任务: 定位登录500错误的根因
判断: none
说明: 当前任务仍在修复 bug 的范围内
```

---

## 示例 2：轻微偏移（drift = minor）
**原始意图**：`feature`（添加导出 Excel 功能）

**当前任务**（architect 执行前）："用户还需要定时导出，是否要加消息队列？"

**判断**：
```
[DRIFT-CHECK]
原始意图: feature
当前任务: 添加定时导出功能
判断: minor
说明: 新增了"定时"需求，但仍在 feature 范围内，需要确认是否要调整架构
```

**动作**：向用户确认 "检测到需求变更：新增定时导出。是否要重新进行架构设计？"

---

## 示例 3：严重偏移（drift = major，必须重新 triage）
**原始意图**：`feature`（添加导出 Excel 功能）

**当前任务**（code 执行前）："重构缓存模块，提升性能"

**判断**：
```
[DRIFT-CHECK]
原始意图: feature
当前任务: 重构缓存模块
判断: major
说明: 当前任务是重构，与原始意图（添加功能）完全不同
```

**动作**：🔴 立即停止，输出：
```
[ESCALATION]
from_skill: code
drift_score: major
reason: 意图从 feature 变成 refactor，需要重新分类
action: 重新执行 /ram-triage
```

---

## 示例 4：累积偏移（多次 minor 后变成 major）
**链路**：triage → grill → architect → code

| 技能 | 原始意图 | 当前任务 | 判断 | 累积偏移 |
|------|----------|----------|------|----------|
| triage | feature | - | - | 0 |
| grill | feature | 澄清需求 | none | 0 |
| architect | feature | 设计导出架构 | none | 0 |
| code | feature | 实现导出 | minor（用户加了"导入"） | 1 |
| tdd | feature | 写测试 | minor（用户加了"数据校验"） | 2 |

**触发重新 triage**：累积偏移 > 2 → 输出 `[ESCALATION]`

---

## 偏移判断标准（快速参考）

| 原始意图 | 当前任务 | 判断 |
|----------|----------|------|
| bug_fix | 修复其他 bug | none |
| bug_fix | 加新功能 | **major** |
| bug_fix | 重构代码 | **major** |
| feature | 实现其他功能 | minor |
| feature | 修复 bug | **major** |
| feature | 重构架构 | minor |
| refactor | 重构其他模块 | none |
| refactor | 加新功能 | **major** |
| review | 审查其他代码 | none |
| review | 写新代码 | **major** |

---

## LLM 执行指南

1. **每个技能前必做**：读取 HANDOFF 中的 `intent` 字段
2. **独立判断**：不要信任上游的 `drift` 值，重新判断
3. **输出格式**：必须输出 `[DRIFT-CHECK]` 块
4. **major 处理**：立即停止，输出 `[ESCALATION]` 块
5. **minor 处理**：向用户确认，不要立即停止
