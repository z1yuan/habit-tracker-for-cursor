# Bug 根因分析目录

这个目录用于存储 Bug 的根因分析（Root Cause Analysis, RCA）文档。

## 目录用途

当遇到 Bug 或处理 GitHub issue 时，使用 RCA 工作流：

1. 收集问题信息
2. 重现问题
3. 调查相关代码
4. 识别根本原因
5. 分析影响
6. 提出解决方案
7. 规划预防措施
8. 生成 RCA 文档保存到这个目录

## 文件命名

RCA 文件使用以下格式：

```
[issue-number]-[short-description].md
```

**示例：**
```
123-login-crash.md
456-data-loss-on-save.md
789-slow-api-response.md
gh-42-memory-leak.md
```

## RCA 文档结构

每个 RCA 文档包含：

- **问题摘要**：Issue 号、日期、严重程度、状态
- **重现步骤**：如何重现问题
- **调查过程**：分析过程记录
- **根本原因**：深层次的原因分析
- **影响分析**：功能、数据、安全影响
- **解决方案**：立即修复和长期方案
- **预防措施**：如何防止类似问题
- **实施计划**：修复的具体步骤
- **时间线**：从报告到修复的完整时间线
- **经验教训**：可以学到什么

## 使用流程

### 完整的 Bug 修复流程

#### 1. 创建 RCA

```
用户: "请为 GitHub issue #123 创建 RCA"
AI: [分析 issue] → 保存到 .cursor-rca/123-description.md
```

#### 2. 审查 RCA

```
用户: "显示 RCA 内容"
AI: [展示根因和解决方案]
```

#### 3. 实施修复

```
用户: "基于这个 RCA 实施修复"
AI: [根据 RCA 中的推荐方案实施修复]
```

#### 4. 更新 RCA

修复完成后更新 RCA 的状态：

```
用户: "更新 RCA 状态为已修复"
AI: [更新 RCA 文档的状态和时间线]
```

## RCA 文档示例

```markdown
# RCA: [Issue #123] 用户登录时应用崩溃

## 问题摘要

**Issue**: #123
**报告日期**: 2024-01-15
**严重程度**: Critical
**状态**: Fixed

### 问题描述
用户在使用特殊字符的密码登录时，应用崩溃并返回 500 错误。

### 影响
- **受影响用户**: ~5% (使用特殊字符密码的用户)
- **受影响功能**: 登录、认证
- **业务影响**: 部分用户无法访问应用

## 重现步骤

1. 访问登录页面
2. 输入有效的邮箱
3. 输入包含 `&` 或 `<` 字符的密码
4. 点击登录按钮

**期望结果**: 成功登录或显示错误消息
**实际结果**: 应用崩溃，返回 500 错误

## 调查过程

### 初步观察
错误日志显示 `UnicodeDecodeError` 在密码验证时发生。

### 相关代码
```python
# file: backend/app/services/auth.py, lines: 67-75
def verify_password(plain_password: str, hashed_password: str) -> bool:
    # BUG: 没有正确处理特殊字符
    return bcrypt.checkpw(plain_password, hashed_password)
```

### Git 历史
```bash
commit abc123 - feat: add password hashing (2024-01-10)
# 这次提交引入了问题
```

## 根本原因

### 直接原因
密码验证函数没有正确处理 Unicode 特殊字符，导致编码错误。

### 根本原因
1. 缺少输入验证和编码处理
2. 测试用例没有覆盖特殊字符场景
3. 代码审查没有发现编码问题

### 为什么现有测试没有捕获
现有测试只使用了简单的 ASCII 字符密码，没有测试特殊字符和 Unicode。

## 影响分析

### 功能影响
- 登录功能对部分用户失效
- 认证流程中断
- 用户会话无法建立

### 数据影响
无数据完整性问题，只是访问受限。

### 安全影响
无直接安全隐患，但可能被用于 DoS 攻击。

## 解决方案

### 立即修复（Hot Fix）
```python
def verify_password(plain_password: str, hashed_password: str) -> bool:
    # 确保正确编码
    plain_bytes = plain_password.encode('utf-8')
    hashed_bytes = hashed_password.encode('utf-8')
    return bcrypt.checkpw(plain_bytes, hashed_bytes)
```

**优点**: 简单快速，直接解决问题
**缺点**: 没有全面的输入验证

### 长期解决方案
```python
def verify_password(plain_password: str, hashed_password: str) -> bool:
    try:
        # 验证输入
        if not plain_password or not hashed_password:
            return False

        # 正确编码
        plain_bytes = plain_password.encode('utf-8')
        hashed_bytes = hashed_password.encode('utf-8')

        # 验证密码
        return bcrypt.checkpw(plain_bytes, hashed_bytes)
    except Exception as e:
        logger.error(f"Password verification error: {e}")
        return False
```

**优点**: 更健壮，有错误处理
**缺点**: 需要更多测试

### 推荐方案
实施长期解决方案，提供完整的错误处理和日志记录。

## 预防措施

### 测试改进
- [x] 添加 Unicode 字符测试用例
- [x] 添加特殊字符测试用例
- [x] 添加边缘情况测试（空密码、超长密码等）

### 代码改进
- [x] 添加输入验证
- [x] 改进错误处理
- [x] 添加详细的日志记录

### 流程改进
- [x] 更新代码审查清单，包含编码检查
- [x] 更新测试指南，要求测试特殊字符
- [x] 添加安全编码文档

## 实施计划

### 阶段 1: 立即修复
- [x] 实施密码编码修复
- [x] 添加特殊字符测试
- [x] 验证修复
- [x] 部署到生产

### 阶段 2: 长期改进
- [x] 重构密码验证逻辑
- [x] 完善测试覆盖
- [x] 更新文档

## 时间线

- **2024-01-15 10:00**: Issue 报告
- **2024-01-15 11:00**: 开始调查
- **2024-01-15 13:00**: 根因识别
- **2024-01-15 15:00**: 修复实施
- **2024-01-15 17:00**: 修复验证
- **2024-01-15 19:00**: 部署到生产
- **2024-01-16**: 监控确认问题解决

## 经验教训

### 做得好的地方
- 快速响应和调查
- 清晰的根因分析
- 全面的测试改进

### 需要改进的地方
- 初始测试覆盖不足
- 代码审查没有捕获编码问题
- 缺少输入验证

### 可应用到其他领域的教训
1. **始终测试特殊字符**：任何接受用户输入的地方都要测试特殊字符
2. **编码处理**：显式处理字符串编码，不要依赖默认行为
3. **错误处理**：添加适当的 try-except 和日志
4. **测试覆盖**：测试用例应该包含常见的边缘情况

## 相关链接

- GitHub Issue: #123
- 修复 PR: #124
- 测试改进 PR: #125
- 相关文档: `.cursor/reference/security-best-practices.md`
```

## RCA 的价值

### 对当前问题
- 系统化的问题分析
- 清晰的修复指导
- 验证修复的完整性

### 对未来
- 学习和改进的机会
- 防止类似问题再次发生
- 团队知识积累

### 对组织
- 展示问题处理能力
- 提高整体代码质量
- 建立持续改进文化

## 最佳实践

### 创建 RCA 时

1. **彻底调查**：不要满足于表面原因
2. **5个为什么**：不断追问"为什么"直到找到根因
3. **数据驱动**：用日志、指标、代码证据支持分析
4. **客观公正**：关注问题，不是责任

### RCA 的质量标准

好的 RCA 应该：
- ✅ 清楚解释根本原因
- ✅ 提供可执行的解决方案
- ✅ 包含预防措施
- ✅ 有具体的时间线
- ✅ 提供学习价值

### 使用 RCA

1. **作为修复指南**：实施建议的解决方案
2. **作为学习材料**：分享给团队学习
3. **作为流程改进**：识别系统性问题
4. **作为文档**：记录重要的技术决策

## 组织建议

### 按严重程度分类

```
.cursor-rca/
├── critical/
│   └── 123-data-loss.md
├── high/
│   └── 456-login-crash.md
├── medium/
│   └── 789-slow-response.md
└── low/
    └── 101-ui-glitch.md
```

### 按组件分类

```
.cursor-rca/
├── backend/
│   ├── 123-auth-issue.md
│   └── 456-db-connection.md
├── frontend/
│   └── 789-render-error.md
└── infrastructure/
    └── 101-deployment-failure.md
```

### 状态标记

在文件名或内容中标记：

```
123-login-crash.md              # 进行中
123-login-crash.fixed.md        # 已修复
123-login-crash.verified.md     # 已验证
```

或在文档内部：

```markdown
**状态**: Investigating / Root Cause Identified / Fixed / Verified
```

## 版本控制

### 推荐做法

**提交到 Git（强烈推荐）**

原因：
- RCA 是重要的技术文档
- 团队成员可以学习
- 历史记录保留决策
- 展示问题处理能力

### 敏感信息处理

如果 RCA 包含敏感信息：
- 脱敏后提交
- 或保存在私有位置
- 或只提交摘要版本

## 清理策略

### 归档

```bash
# 按年份归档
mkdir -p .cursor-rca/archive/2024
mv .cursor-rca/*.verified.md .cursor-rca/archive/2024/
```

### 保留

永久保留：
- Critical 级别的 RCA
- 引发重大改进的 RCA
- 有高学习价值的 RCA
- 展示系统性问题的 RCA

## 相关工作流

- **bug-fix-rca.md** - 创建 RCA 文档
- **implement-fix.md** - 基于 RCA 实施修复
- **code-review.md** - 代码审查（预防问题）
- **validate.md** - 验证修复

## 获取帮助

- 查看 `.cursor/rules/bug-fix-rca.md` 了解 RCA 流程
- 查看 `.cursor/rules/implement-fix.md` 了解修复流程
- 直接问 AI："如何创建/使用 RCA？"
- 查看现有的 RCA 示例学习

## RCA 模板

快速开始，使用这个模板：

```markdown
# RCA: [Issue #XXX] [简短描述]

## 问题摘要
**Issue**: #XXX
**日期**: YYYY-MM-DD
**严重程度**: Critical/High/Medium/Low
**状态**: Investigating

### 问题描述
[描述]

## 重现步骤
1.
2.
3.

## 根本原因
[分析]

## 解决方案
[方案]

## 预防措施
- [ ] 测试改进
- [ ] 代码改进
- [ ] 流程改进

## 经验教训
[学到了什么]
```

---

**从每个 Bug 中学习和成长！** 🐛→📚
