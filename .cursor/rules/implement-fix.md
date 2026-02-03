# Implement Fix: 实施 Bug 修复

## 目标

基于 RCA（根因分析）文档实施 bug 修复。

## 何时使用

- RCA 文档已完成
- 根因已识别
- 修复方案已确定
- 准备实施修复

## 实施流程

### 1. 阅读 RCA 文档

阅读对应的 RCA 文档：`.cursor-rca/[issue-number]-[description].md`

**理解：**
- 根本原因
- 推荐的解决方案
- 需要添加的测试
- 预防措施

### 2. 创建修复分支

```bash
git checkout -b fix/issue-123-short-description
```

### 3. 实施修复

按照 RCA 中的推荐方案实施修复：

**步骤：**
1. 定位问题代码
2. 实施修复
3. 添加或更新注释
4. 确保代码符合项目标准

### 4. 添加测试

**必须添加的测试：**

#### 重现测试
```python
def test_bug_123_reproduction():
    """Test case that reproduces the original bug"""
    # 按照 issue 中的步骤重现问题
    # 在修复前，这个测试应该失败
    # 修复后，这个测试应该通过
```

#### 边缘情况测试
```python
def test_bug_123_edge_cases():
    """Test edge cases related to bug #123"""
    # 测试相关的边缘情况
```

#### 回归测试
```python
def test_bug_123_regression():
    """Ensure fix doesn't break existing functionality"""
    # 确保修复没有破坏现有功能
```

### 5. 运行验证

按顺序运行所有验证：

```bash
# 1. 运行新添加的测试
pytest tests/path/to/test_fix.py -v

# 2. 运行相关模块的所有测试
pytest tests/path/to/module/ -v

# 3. 运行完整测试套件
pytest

# 4. 运行 linting
ruff check .

# 5. 运行类型检查
mypy app/
```

### 6. 手动验证

按照 issue 中的重现步骤手动验证：

- [ ] 按照原始步骤操作
- [ ] 确认问题已修复
- [ ] 测试边缘情况
- [ ] 测试相关功能没有破坏

### 7. 更新文档

如果需要，更新相关文档：

- [ ] API 文档
- [ ] 用户指南
- [ ] 代码注释
- [ ] CHANGELOG.md

### 8. 准备提交

创建提交：

```bash
git add .
git commit -m "$(cat <<'EOF'
fix: resolve [issue description] (#123)

Root cause: [简短的根因描述]

Changes:
- [主要更改 1]
- [主要更改 2]

Tests:
- Added test for bug reproduction
- Added edge case tests
- All tests passing

Fixes #123
EOF
)"
```

### 9. 更新 RCA 文档

更新 RCA 文档的状态和时间线：

```markdown
**状态**: Fixed

## 时间线
- ...
- **YYYY-MM-DD HH:MM**: 修复实施完成
- **YYYY-MM-DD HH:MM**: 所有测试通过
- **YYYY-MM-DD HH:MM**: 提交创建
```

## 验证清单

修复完成前确保：

- [ ] 根因问题已解决
- [ ] 添加了重现测试（修复前失败，修复后通过）
- [ ] 添加了边缘情况测试
- [ ] 所有新测试通过
- [ ] 所有现有测试通过
- [ ] Linting 通过
- [ ] 类型检查通过
- [ ] 手动验证确认修复
- [ ] 相关功能没有破坏
- [ ] 文档已更新（如需要）
- [ ] RCA 文档已更新
- [ ] 提交信息清晰且引用 issue

## 输出报告

提供修复报告：

```
═══════════════════════════════════════
      Bug 修复报告
═══════════════════════════════════════

Issue: #123
根本原因: [简短描述]

修复内容:
  ✅ 实施了推荐的解决方案
  ✅ 添加了 3 个新测试
  ✅ 更新了相关文档

测试结果:
  ✅ 新测试: 3/3 通过
  ✅ 模块测试: 45/45 通过
  ✅ 完整套件: 287/287 通过
  ✅ Linting: 通过
  ✅ 类型检查: 通过

手动验证:
  ✅ 原始问题已修复
  ✅ 边缘情况正常工作
  ✅ 相关功能未受影响

提交:
  Hash: abc123def456
  消息: fix: resolve [description] (#123)
  分支: fix/issue-123-short-description

═══════════════════════════════════════
准备创建 Pull Request
═══════════════════════════════════════
```

## Pull Request 准备

准备创建 PR 时包含：

**PR 标题**：`fix: resolve [issue description] (#123)`

**PR 描述**：
```markdown
## 问题描述
Fixes #123

[问题的简要描述]

## 根本原因
[根因的简短描述]

## 解决方案
[实施的解决方案描述]

## 更改
- [更改 1]
- [更改 2]

## 测试
- [x] 添加了重现测试
- [x] 添加了边缘情况测试
- [x] 所有测试通过
- [x] 手动验证完成

## 相关文档
- RCA: `.cursor-rca/[issue-number]-[description].md`
```

## 示例对话

**用户**："请基于 RCA 实施修复"

**AI**：
- 读取 RCA 文档
- 创建修复分支
- 实施推荐的解决方案
- 添加全面的测试
- 运行所有验证
- 手动验证修复
- 创建提交
- 更新 RCA 文档
- 提供修复报告
- 准备 PR 信息
