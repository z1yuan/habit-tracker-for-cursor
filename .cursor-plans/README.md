# 功能实现计划目录

这个目录用于存储功能实现计划文档。

## 目录用途

当你使用"规划功能"工作流时，AI 会：

1. 分析你的功能需求
2. 研究代码库模式
3. 查找相关文档
4. 创建全面的实现计划
5. 将计划保存到这个目录

## 文件命名

计划文件使用 kebab-case 命名：

```
add-user-authentication.md
implement-search-api.md
refactor-database-layer.md
add-payment-integration.md
```

## 计划文件结构

每个计划文件包含：

- **功能描述**：功能的详细说明
- **用户故事**：As a... I want... So that...
- **上下文参考**：相关代码、文档、模式
- **实施计划**：分阶段的实施策略
- **逐步任务**：原子化的可执行任务
- **测试策略**：单元测试、集成测试
- **验证命令**：用于验证每个步骤
- **验收标准**：完成的定义

## 使用流程

### 1. 创建计划

```
用户: "请规划 [功能描述] 的实现"
AI: [分析并创建计划] → 保存到 .cursor-plans/feature-name.md
```

### 2. 执行计划

```
用户: "按照计划 .cursor-plans/feature-name.md 执行实现"
AI: [逐步执行计划中的所有任务]
```

### 3. 计划回顾

完成实现后，计划文件作为：
- 实现的参考文档
- 决策记录
- 未来类似功能的模板

## 计划文件示例

参考 `.cursor/rules/plan-feature.md` 查看完整的计划模板。

简要示例：

```markdown
# 功能：添加用户认证

## 功能描述
实现基于 JWT 的用户认证系统...

## 相关代码库文件
- `backend/app/models/user.py` - 用户模型
- `backend/app/api/auth.py` - 认证端点模板

## 逐步任务

### CREATE backend/app/schemas/auth.py
- **IMPLEMENT**: 定义 LoginRequest, TokenResponse schemas
- **PATTERN**: 参考 backend/app/schemas/user.py:10-25
- **VALIDATE**: `mypy backend/app/schemas/auth.py`

### UPDATE backend/app/api/auth.py
- **IMPLEMENT**: 添加 /login 端点
- **PATTERN**: 参考 backend/app/api/users.py:45-67
- **VALIDATE**: `pytest tests/test_auth.py::test_login`

...更多任务...

## 验证命令
- `pytest tests/test_auth.py -v`
- `ruff check backend/`
- `mypy backend/app/`
```

## 最佳实践

### 创建计划时

1. **上下文丰富**：包含足够的参考和示例
2. **任务原子**：每个任务应该独立且可测试
3. **验证明确**：每个任务都有验证命令
4. **模式参考**：引用具体的文件和行号

### 使用计划时

1. **按顺序执行**：任务是按依赖关系排序的
2. **立即验证**：完成每个任务后立即验证
3. **记录偏离**：如果偏离计划，记录原因
4. **更新计划**：发现问题时更新计划

### 计划后

1. **保留文档**：计划是宝贵的文档
2. **提取模式**：识别可重用的模式
3. **改进流程**：反思什么有效什么无效
4. **分享经验**：好的计划可以作为模板

## 计划类型

### 新功能计划
- 从零开始实现新功能
- 需要最详细的上下文和模式

### 增强计划
- 改进现有功能
- 重点关注集成点和兼容性

### 重构计划
- 改进代码结构
- 确保行为不变（需要充分的测试）

### Bug 修复计划
- 基于 RCA（根因分析）
- 包含防止回归的测试

## 组织建议

### 按功能分类

如果项目很大，可以创建子目录：

```
.cursor-plans/
├── authentication/
│   ├── add-jwt-auth.md
│   └── add-oauth.md
├── api/
│   ├── implement-search.md
│   └── add-pagination.md
└── database/
    └── migrate-to-postgres.md
```

### 标记状态

在文件名中标记状态（可选）：

```
add-user-auth.md           # 进行中
add-user-auth.done.md      # 已完成
add-user-auth.abandoned.md # 已放弃
```

或在文件顶部添加状态：

```markdown
# 功能：添加用户认证

**状态**: In Progress / Completed / On Hold
**开始日期**: 2024-01-15
**完成日期**: 2024-01-18
```

## 版本控制

### 应该提交到 Git 吗？

**选项 1：提交（推荐）**

优点：
- 作为项目文档的一部分
- 团队成员可以看到规划过程
- 历史记录保留决策上下文

缺点：
- 仓库会稍微大一些

**选项 2：不提交**

如果选择不提交，添加到 `.gitignore`：
```
.cursor-plans/
```

优点：
- 保持仓库简洁
- 个人工作文件不影响团队

缺点：
- 失去文档价值
- 无法在团队间共享规划

**建议**：提交到 Git，它们是有价值的项目文档。

## 清理策略

### 定期清理

考虑定期清理旧的计划文件：

```bash
# 归档旧计划
mkdir -p .cursor-plans/archive/2024-01
mv .cursor-plans/*.done.md .cursor-plans/archive/2024-01/

# 或删除很旧的已完成计划
find .cursor-plans -name "*.done.md" -mtime +90 -delete
```

### 保留重要计划

以下计划值得长期保留：
- 核心功能的实现计划
- 重大重构的计划
- 作为未来参考的模板计划
- 包含重要架构决策的计划

## 获取帮助

- 查看 `.cursor/rules/plan-feature.md` 了解如何创建计划
- 查看 `.cursor/rules/execute.md` 了解如何执行计划
- 直接问 AI："如何创建/使用功能实现计划？"

---

**良好的规划是成功实现的一半！** 📋
