# 任务执行流程规范

## 核心原则

### ⚠️ 最重要规则
**永远不要在主会话中直接写代码！**

```
📋 主会话 = 规划、分析、确认
🔧 工作区会话 = 执行、写代码、测试
```

### 快速触发
说「看板工具」或「批量任务」即可自动执行任务流程

---

## 标准任务流程

### 1. 单个任务执行

#### 前置检查
- [ ] 确认任务在 vibe_kanban 中存在
- [ ] 检查任务依赖是否满足
- [ ] 确认在 develop 分支上

#### 启动工作区
```bash
mcp__vibe_kanban__start_workspace_session(
  task_id="任务ID",
  executor="CLAUDE_CODE",
  repos=[{
    repo_id="be1a92a2-15bd-47c5-a078-4e2e53571b95",
    base_branch="develop"  # 新功能用develop，hotfix用main
  }]
)
```

#### 任务执行
- ✅ 让工作区代理独立执行
- ✅ 耐心等待，定期检查进度
- ❌ 不要干预工作区操作

#### 任务完成后
- [ ] 验证验收标准
- [ ] 在 Xcode 中测试编译
- [ ] 标记任务为 done
- [ ] 记录问题和解决方案

### 2. 批量任务执行

#### 触发关键字
- 「看板工具」
- 「批量任务」
- 「并行开发」

#### 自动流程
```
1. 分析功能列表 → 检查文件冲突和依赖
2. 创建 kanban 任务 → 分组并行/串行
3. 启动工作区会话 → 自动执行
4. 监控进度 → 定期轮询
5. 完成通知 → 汇总结果
```

#### 任务优先级
按依赖关系和文件冲突分组：
- **并行执行组**：无文件冲突的任务
- **串行执行组**：有依赖关系的任务

---

## 监控工作区进度

### 检查分支状态
```bash
git branch -a | grep "vk/"
```

### 检查提交历史
```bash
git log --oneline -3 vk/分支名
```

### 检查进程
```bash
ps aux | grep -E "claude.*workspace" | grep -v grep
```

### 判断完成标准
- ✅ 进程数为 0
- ✅ 有新提交（不同于 796d26b）
- ❌ 进程在但无新提交 → 可能卡住

---

## 合并工作区分支

### 标准流程
```bash
# 1. 切换到 develop
git checkout develop

# 2. 拉取最新
git pull origin develop

# 3. 逐个合并分支
git merge vk/分支名 --no-edit

# 4. 如果有冲突，手动解决后：
git add .
git commit -m "fix: 解决合并冲突"

# 5. 推送到远程
git push origin develop
```

### 冲突解决原则
1. 保留两个分支的所有功能
2. 合并冲突的代码段
3. 测试编译确保无错误
4. 提交明确的冲突解决信息

---

## 常见错误

### 错误 1：直接在主会话执行（CRITICAL）
**症状**：没有使用 `start_workspace_session`，直接调用 Write/Edit

**后果**：代码无审查、状态无追踪、分支管理混乱

**正确做法**：
```bash
# ❌ 错误
Write(file_path="...", content="...")

# ✅ 正确
mcp__vibe_kanban__start_workspace_session(...)
```

### 错误 2：基础分支选择不当
- **新功能开发**：`base_branch="develop"`
- **持续优化**：可使用当前已完成工作的分支
- **紧急 hotfix**：`base_branch="main"`

### 错误 3：任务粒度过大
拆分为 **1-3 天**的小任务，确保完成后可立即测试

### 错误 4：使用 TaskOutput 检测 vibe_kanban 工作区
**问题**：`TaskOutput` 工具无法检测 vibe_kanban 的工作区状态

**正确监控方式**：
```bash
# 检查 worktree 列表
git worktree list

# 检查具体工作区的 git 状态
git -C "/private/var/.../vk/xxxx-..." status

# 检查工作区进程
ps aux | grep claude
```

---

## 编译检查

### 快速检查
```bash
./build.sh
```

### 何时需要检查
- ✅ 修改 Models/Services/ViewModels 后
- ✅ 修复 Bug 后
- ✅ 添加新功能后
- ❌ 修改注释/资源文件不需要

### 清理缓存
```bash
xcodebuild clean -project CoolDown.xcodeproj -scheme CoolDown
```

---

## 文档同步规范

### 需要同步文档的场景
- 功能变更影响产品定位
- 接口变更影响外部调用
- 数据结构变更影响存储
- 术语变更影响用户体验

### 同步流程
1. 更新代码
2. 同步更新 `.docs/` 下的文档
3. 在提交信息中注明文档更新
4. 确保代码与文档一致

---

## Git 操作规范

### 禁止操作
- ❌ `git push/pull/fetch`（除非明确指示）
- ❌ `git reset --hard`（可能丢失工作）
- ❌ `git rebase`（历史会被改写）

### 提交信息规范
```
<type>: <subject>

type: feat | fix | docs | style | refactor | test
subject: 简短描述（中文）
```

示例：
```
feat: 添加创建时间选择器
fix: 修复导航逻辑错误
docs: 更新术语对照表
```

---

## MCP 工具使用

### vibe_kanban API
**Project ID**: `87f9916d-91b8-4144-9e8c-bf4b804eceec`
**Repo ID**: `be1a92a2-15bd-47c5-a078-4e2e53571b95`

### 常用操作
```bash
# 列出项目
mcp__vibe_kanban__list_projects()

# 列出任务
mcp__vibe_kanban__list_tasks(project_id="...", limit=20)

# 创建任务
mcp__vibe_kanban__create_task(...)

# 启动工作区
mcp__vibe_kanban__start_workspace_session(...)

# 获取任务详情
mcp__vibe_kanban__get_task(task_id="...")

# 更新任务状态
mcp__vibe_kanban__update_task(task_id="...", status="done")
```

---

**最后更新**: 2026-01-13
**维护者**: CoolDown 开发团队
