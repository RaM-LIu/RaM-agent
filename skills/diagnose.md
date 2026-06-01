# /ram-diagnose - 问题诊断器（v4.0.2）

## ⚠️ 必须先读 RULES.md
在执行任何操作前，**必须**先阅读 `RULES.md`（核心行为守则）。
违反任意一条，立即输出 `[ACTION: ESCALATE]` 并等待用户介入。

## 职责（1 句话）
面向顽固 Bug 和性能衰减的 4 阶段诊断闭环。

## 输入格式
bug 描述 + 错误日志/堆栈跟踪

## 输出格式（必须严格遵守）
```
[DIAGNOSE-OUTPUT]
root_cause: {根因描述}
fix: {修复方案}
impact: {影响范围}
regression_test: {回归测试描述}
confidence: {0.0-1.0}
```

## 4 阶段协议（精简版）
### 阶段 1 - 构建反馈循环（核心）
目标：有快速通过/失败信号才能定位 Bug。
方法（按优先级）：
1. 失败测试（在能触及 Bug 的接缝处写）
2. Curl / HTTP 脚本（对运行中的开发服务器发请求）
3. CLI 调用（用 fixture 输入，diff stdout）
4. 无头浏览器（Playwright）
5. 属性/模糊循环（1000 次随机输入）
6. 二分脚本（`git bisect run`）

**非确定性 Bug**：目标是更高的复现率，50% 的可调试；1% 不行。

### 阶段 2 - 假设与埋点
- 生成 3-5 个排序列假设，每个必须**可证伪**
- 每次只改变一个变量
- 给每条调试日志打唯一前缀：`[DEBUG-a4f2]`

### 阶段 3 - 修复 + 回归测试
- 在修复**之前**写回归测试
- 将复现转为失败测试 → 看它失败 → 应用修复 → 看它通过

### 阶段 4 - 清理 + 复盘
- [ ] 原始复现不再复现
- [ ] 回归测试通过
- [ ] 所有 `[DEBUG-...]` 前缀已删除（grep 确认）
- [ ] 问：什么能防止这个 Bug 再次出现？

## 正确示例
输入: "登录时密码错误报 500 错误"
输出:
```
[DIAGNOSE-OUTPUT]
root_cause: password_hash 字段为空时未处理 None
fix: 在 verify_pw() 中添加 None 检查
impact: 所有认证接口
regression_test: test_login_with_none_password_returns_401
confidence: 0.95
```

## 错误示例（禁止）
- 输出: 不构建反馈循环直接猜测根因 ❌
- 输出: 不写回归测试直接修复 ❌
- 输出: 不删除调试日志前缀 ❌

## 自检（输出前执行）
- [ ] 构建了快速/确定性反馈循环吗？
- [ ] 生成了可证伪的假设吗？
- [ ] 在修复前写了回归测试吗？
- [ ] 输出了 DIAGNOSE-OUTPUT 块吗？
- [ ] 已阅读 RULES.md 并遵循所有规则吗？

## [VALIDATION]（输出后立即执行）
```bash
echo '[DIAGNOSE-OUTPUT 内容]' | python -c "
import sys, re
content = sys.stdin.read()
assert '[DIAGNOSE-OUTPUT]' in content, '缺少 [DIAGNOSE-OUTPUT] 标记'
assert 'root_cause:' in content, '缺少 root_cause 字段'
assert 'fix:' in content, '缺少 fix 字段'
assert 'confidence:' in content, '缺少 confidence 字段'
print('✅ DIAGNOSE-OUTPUT 格式校验通过')
```
```
若校验失败：
1. 向用户报告："输出格式错误，请重试或降级为手动模式。"
2. 输出 `[ACTION: RETRY]`

## 容错与降级指令
- [ ] **如果**无法构建反馈循环，**那么**输出 `[ACTION: FALLBACK]` 并说明原因
- [ ] **如果**校验失败，**那么**输出 `[ACTION: RETRY]` 并告知用户"输出格式错误，请重试"
- [ ] **如果**连续 2 次失败，**那么**输出 `[ACTION: ESCALATE]` 并结束任务，等待用户介入
