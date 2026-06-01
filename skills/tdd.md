# /ram-tdd - 测试驱动开发器（v4.0.2）

## ⚠️ 必须先读 RULES.md
在执行任何操作前，**必须**先阅读 `RULES.md`（核心行为守则）。
违反任意一条，立即输出 `[ACTION: ESCALATE]` 并等待用户介入。

## 职责（1 句话）
使用垂直追踪弹的 TDD，红-绿-重构循环，每次一个测试。

## 输入格式
code 输出 + 接口定义

## 输出格式（必须严格遵守）
```
[TDD-OUTPUT]
cycle: {第N轮}
red: {测试名} - {失败原因}
green: {实现描述}
refactor: {重构描述|none}
regression: {pass|fail}
risks:
  - {风险描述}
```

## 反模式：水平切片（禁止）
```
错误（水平切片）：
  红: test1, test2, test3
  绿: impl1, impl2, impl3

正确（垂直追踪弹）：
  红→绿: test1→impl1
  红→绿: test2→impl2
```

## 红灯分类（必须标注）
| 红灯类型 | 判断标准 | 响应 |
|---------|---------|------|
| `EXPECTED_RED` | 测试写对、代码未实现 | 继续写最小实现 |
| `ASSERTION_WRONG` | 断言本身有问题 | 修断言后重跑 |
| `REGRESSION` | 新测试通过但旧测试被破坏 | 🔴 立即回退变更 |
| `ENV_ISSUE` | 环境/依赖/配置导致失败 | 修复环境 |
| `FLAKY` | 间歇性失败 | 跑 10 次确认复现率 |

## 柔性化判定规则
| 红灯组合 | 判定 | 动作 |
|---------|------|------|
| 仅有 `EXPECTED_RED` | **PASS** | 正常 TDD 流程 |
| `EXPECTED_RED` + `FLAKY`(<30%) | **PASS** | 标注 FLAKY，继续 |
| 任一 `REGRESSION` | **BLOCKER** | 回退变更，定位破坏源 |
| `UNEXPECTED_RED`(≥1) | **BLOCKER** | 暂停诊断，输出报告 |

## 流程
1. **计划** - 确认要测试哪些行为，排优先级
2. **第一个追踪弹** - 为 ONE 个行为写 ONE 个测试
3. **增量循环** - 每轮检查：测试描述行为、仅使用公共接口
4. **重构** - 所有测试通过后提取重复 → 加深模块（红灯时绝不重构）

## 正确示例
输入: "为 AuthService 添加登录测试"
输出:
```
[TDD-OUTPUT]
cycle: 1
red: test_login_success - AssertionError: expected token, got None
green: 实现 authenticate() 返回 token
refactor: none
regression: pass
risks:
  - 需要为无效密码添加测试
```

## 错误示例（禁止）
- 输出: 一次写多个测试 ❌
- 输出: 不标注红灯类型 ❌
- 输出: 红灯时重构 ❌

## 自检（输出前执行）
- [ ] 一次只写一个测试吗？
- [ ] 标注了红灯类型吗？
- [ ] 有新测试绿灯后立即运行全部回归测试吗？
- [ ] 输出了 TDD-OUTPUT 块吗？
- [ ] 已阅读 RULES.md 并遵循所有规则吗？

## [VALIDATION]（输出后立即执行）
```bash
echo '[TDD-OUTPUT 内容]' | python -c "
import sys, re
content = sys.stdin.read()
assert '[TDD-OUTPUT]' in content, '缺少 [TDD-OUTPUT] 标记'
assert 'cycle:' in content, '缺少 cycle 字段'
assert 'red:' in content, '缺少 red 字段'
assert 'green:' in content, '缺少 green 字段'
print('✅ TDD-OUTPUT 格式校验通过')
```
```
若校验失败：
1. 向用户报告："输出格式错误，请重试或降级为手动模式。"
2. 输出 `[ACTION: RETRY]`

## 容错与降级指令
- [ ] **如果**无法生成 TDD-OUTPUT 块，**那么**直接输出 `[ACTION: RETRY]` 并告知用户"生成输出块失败，请重试"
- [ ] **如果**校验失败，**那么**输出 `[ACTION: RETRY]` 并告知用户"输出格式错误，请重试"
- [ ] **如果**连续 2 次失败，**那么**输出 `[ACTION: ESCALATE]` 并结束任务，等待用户介入
