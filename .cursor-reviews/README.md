# 代码审查报告目录

这个目录用于存储代码审查报告文档。

## 目录用途

当你使用"代码审查"工作流时，AI 会：

1. 检查 git 状态和 diff
2. 读取所有更改的文件
3. 分析潜在问题（逻辑、安全、性能、质量）
4. 验证问题的真实性
5. 生成详细的审查报告
6. 保存报告到这个目录

## 文件命名

审查报告文件可以使用：

**基于日期：**
```
review-2024-01-15.md
review-2024-01-15-afternoon.md
```

**基于功能：**
```
review-user-auth-implementation.md
review-api-refactor.md
```

**基于提交：**
```
review-abc123-add-feature.md
```

## 报告文件结构

每个审查报告包含：

- **统计信息**：修改/添加/删除的文件和行数
- **问题列表**：每个问题包含
  - 严重程度（critical/high/medium/low）
  - 文件路径
  - 行号
  - 问题描述
  - 详细说明
  - 修复建议
- **总结**：整体评估

## 使用流程

### 1. 进行代码审查

```
用户: "请审查我的代码更改"
AI: [分析所有更改] → 保存到 .cursor-reviews/review-[name].md
```

### 2. 查看报告

```
用户: "显示审查报告"
AI: [展示报告内容和发现的问题]
```

### 3. 修复问题

```
用户: "修复审查中发现的问题"
AI: [根据报告中的建议修复问题]
```

或使用单独的工作流：

```
用户: "请阅读 .cursor-reviews/review-xxx.md 并修复问题"
AI: [根据审查报告逐个修复]
```

## 报告文件示例

```markdown
# 代码审查报告
日期：2024-01-15 14:30

## 统计
- 修改的文件：5
- 添加的文件：3
- 删除的文件：0
- 新增行数：287
- 删除行数：45

## 发现的问题

### Issue 1
**severity**: critical
**file**: backend/app/api/auth.py
**line**: 67
**issue**: SQL 注入漏洞
**detail**: 用户输入直接拼接到 SQL 查询中，存在注入风险
**suggestion**: 使用参数化查询或 ORM 方法：`session.query(User).filter(User.email == email)`

### Issue 2
**severity**: high
**file**: backend/app/services/user_service.py
**line**: 123
**issue**: 缺少错误处理
**detail**: 数据库操作没有 try-except 块，异常会向上传播
**suggestion**: 添加适当的错误处理：
```python
try:
    result = await db.execute(query)
except SQLAlchemyError as e:
    logger.error(f"Database error: {e}")
    raise HTTPException(status_code=500, detail="Database error")
```

### Issue 3
**severity**: medium
**file**: frontend/src/components/UserForm.tsx
**line**: 45
**issue**: 未处理异步错误
**detail**: fetch 调用没有错误处理
**suggestion**: 添加 try-catch 或 .catch() 处理错误

## 总结
发现 3 个问题：1 个关键，1 个高严重性，1 个中等。
建议修复关键和高严重性问题后再提交。

## 正面反馈
- 代码结构清晰
- 命名规范一致
- 测试覆盖充分
```

## 严重程度级别

### Critical（关键）
- 安全漏洞（SQL 注入、XSS、认证绕过等）
- 数据丢失风险
- 严重的逻辑错误
- 生产环境崩溃风险

**必须修复后才能提交**

### High（高）
- 明显的 bug
- 重要功能的逻辑错误
- 性能严重下降
- 缺少关键错误处理

**强烈建议修复后提交**

### Medium（中等）
- 小的逻辑问题
- 代码质量问题
- 轻微的性能问题
- 不一致的模式

**建议修复，可以在后续 PR 中处理**

### Low（低）
- 风格不一致
- 命名可以改进
- 可读性问题
- 文档缺失

**可以在时间允许时修复**

## 审查重点

### 逻辑错误
- Off-by-one 错误
- 边界条件处理
- 空值处理
- 条件逻辑正确性

### 安全问题
- 输入验证
- SQL 注入
- XSS 漏洞
- 认证和授权
- 敏感信息暴露

### 性能问题
- N+1 查询
- 不必要的循环
- 低效的算法
- 内存泄漏风险

### 代码质量
- DRY 原则
- 函数复杂度
- 命名清晰度
- 类型注解

### 模式一致性
- 遵循项目约定
- 与现有代码一致
- 使用已有工具/模式
- 测试标准

## 最佳实践

### 审查时机

**推荐时机：**
- 完成功能实现后
- 运行验证测试后
- 创建 PR 之前
- 每次重要更改后

**不推荐时机：**
- 代码还没写完
- 测试还没通过
- 只是临时提交

### 处理审查结果

1. **Critical/High 问题**：立即修复
2. **Medium 问题**：当前 PR 中修复或创建 follow-up issue
3. **Low 问题**：记录下来，批量处理或忽略

### 审查报告的价值

审查报告不仅用于当前修复，还是：

- **学习材料**：了解常见错误
- **团队知识**：分享给团队成员
- **流程改进**：识别反复出现的问题
- **质量指标**：跟踪代码质量趋势

## 组织建议

### 按时间归档

```
.cursor-reviews/
├── 2024/
│   ├── 01/
│   │   ├── review-2024-01-15.md
│   │   └── review-2024-01-18.md
│   └── 02/
│       └── review-2024-02-03.md
└── README.md
```

### 按功能分组

```
.cursor-reviews/
├── authentication/
│   └── review-jwt-implementation.md
├── api/
│   └── review-search-endpoint.md
└── frontend/
    └── review-user-form.md
```

### 标记状态

在文件名或内容中标记状态：

```markdown
# 代码审查报告

**状态**: Issues Found / Fixed / Verified
**审查日期**: 2024-01-15
**修复日期**: 2024-01-16
```

## 自动化和集成

### Pre-commit Hook

考虑在提交前自动运行代码审查：

```bash
# .git/hooks/pre-commit
#!/bin/bash
echo "运行代码审查..."
# 调用 AI 进行审查
# 如果发现 critical 问题，阻止提交
```

### CI/CD 集成

在 CI pipeline 中包含代码审查步骤：

```yaml
# .github/workflows/review.yml
- name: Code Review
  run: |
    # 生成审查报告
    # 如果有 critical 问题，失败 CI
```

## 版本控制

### 应该提交到 Git 吗？

**选项 1：提交（推荐用于团队）**

优点：
- 团队共享审查结果
- 历史记录保留
- 可追踪质量趋势

**选项 2：不提交（适合个人项目）**

添加到 `.gitignore`：
```
.cursor-reviews/
```

优点：
- 保持仓库简洁
- 个人工作笔记

**建议**：
- 团队项目：提交
- 个人项目：根据偏好

## 清理策略

### 定期清理

```bash
# 归档旧的审查报告
mkdir -p .cursor-reviews/archive/2024
mv .cursor-reviews/review-2024-*.md .cursor-reviews/archive/2024/

# 删除很旧的报告
find .cursor-reviews -name "*.md" -mtime +180 -delete
```

### 保留重要报告

保留包含以下内容的报告：
- 发现重大安全问题的报告
- 包含重要学习点的报告
- 作为团队培训材料的报告
- 引发流程改进的报告

## 获取帮助

- 查看 `.cursor/rules/code-review.md` 了解审查流程
- 直接问 AI："如何进行代码审查？"
- 查看现有的审查报告学习模式

## 相关工作流

- **code-review.md** - 进行代码审查
- **code-review-fix.md** - 修复审查中发现的问题（如果有单独的规则）
- **validate.md** - 运行自动化验证

---

**代码审查是保证质量的关键！** 🔍
