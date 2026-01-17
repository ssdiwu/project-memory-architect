# 文档同步规范

## 原则

**逻辑变更若影响功能、接口或数据，必须同步更新对应文档**

---

## 文档结构

```
CoolDown/
├── .docs/
│   ├── requirements.md       # 产品需求文档
│   ├── design.md            # 技术架构文档
│   ├── data_spec.md         # 数据规范文档
│   ├── tasks.md             # 任务规划文档
│   └── issues-analysis.md   # 问题排查文档
└── .claude/
    ├── CLAUDE.md            # 主项目指南
    └── rules/               # 模块化规则
        ├── swift-conventions.md
        ├── task-workflow.md
        ├── product-philosophy.md
        └── documentation-sync.md
```

---

## 同步触发条件

### 必须同步文档的场景

#### 1. 功能变更
- ✅ 新增功能模块
- ✅ 修改现有功能行为
- ✅ 移除功能

**影响文档**：`requirements.md`

#### 2. 接口变更
- ✅ ViewModel 方法签名变更
- ✅ Service 层 API 变更
- ✅ 数据模型属性变更

**影响文档**：`design.md`, `data_spec.md`

#### 3. 数据结构变更
- ✅ SwiftData 模型属性增删
- ✅ 枚举 case 变更
- ✅ 关系变更

**影响文档**：`data_spec.md`

#### 4. 术语变更
- ✅ 产品术语统一
- ✅ UI 文案调整
- ✅ 状态名称变更

**影响文档**：
- `requirements.md`（产品需求）
- `product-philosophy.md`（术语对照表）

#### 5. 流程变更
- ✅ 任务执行流程调整
- ✅ 工作流优化

**影响文档**：`task-workflow.md`

---

## 同步流程

### 标准流程
```
1. 修改代码
2. 识别影响范围
3. 更新对应文档
4. 在提交信息中注明
5. 确保代码与文档一致
```

### 提交信息格式
```bash
# 功能变更
feat: 添加创建时间选择器
docs: 同步更新 requirements.md 和 design.md

# 术语变更
docs: 更新术语对照表（愿望→清醒）
fix: 更新所有视图中的标题文案

# 数据模型变更
refactor: 重构 WishItem 模型
docs: 更新 data_spec.md 中的数据结构定义
```

---

## 文档内容规范

### requirements.md
**用途**：产品需求和功能定义

**包含内容**：
- 产品概述和定位
- 核心功能描述
- 用户画像和使用场景
- UI/UX 设计原则
- **术语对照表**
- **状态设计规范**

**更新时机**：
- 新增/移除功能
- 术语统一变更
- UI 规范调整

### design.md
**用途**：技术架构和实现

**包含内容**：
- 技术栈选型
- 架构模式（MVVM + Repository）
- 层级划分
- 数据流设计
- 并发处理

**更新时机**：
- 架构调整
- 新增技术组件
- 性能优化方案

### data_spec.md
**用途**：数据模型和存储规范

**包含内容**：
- SwiftData 模型定义
- 枚举类型
- 计算属性说明
- 关系定义
- 数据迁移策略

**更新时机**：
- 模型属性增删
- 枚举 case 变更
- 关系调整

### tasks.md
**用途**：任务规划和进度追踪

**包含内容**：
- 开发里程碑
- 任务拆分
- 进度记录
- 依赖关系

**更新时机**：
- 新增里程碑
- 完成阶段任务
- 调整计划

### issues-analysis.md
**用途**：问题排查和解决方案

**包含内容**：
- Bug 记录
- 问题根因分析
- 解决方案
- 预防措施

**更新时机**：
- 发现并解决问题后
- 记录有价值的排查经验

---

## 版本管理

### 文档版本号
```markdown
**文档版本**: v1.0
**创建日期**: 2026-01-12
**最后更新**: 2026-01-13
```

### 更新日志格式
```markdown
## 📝 更新日志

### v1.1 (2026-01-13)
- 新增术语对照表
- 新增状态设计规范
- 「恋爱」情绪改为「种草」
- 文案统一：愿望清单→清醒

### v1.0 (2026-01-12)
- 初始版本
```

---

## 常见错误

### 错误 1：只改代码不改文档
**症状**：代码已变更，文档仍是旧版本

**后果**：
- 新成员误解产品功能
- 后续开发基于过时文档
- 代码与文档脱节

**预防**：提交前检查是否需要更新文档

### 错误 2：文档过于详细或过于简略
**过于详细**：
- ❌ 记录每次代码修改
- ❌ 文档变成代码注释

**过于简略**：
- ❌ 只写"更新了某功能"
- ❌ 没有说明变更原因和影响

**正确做法**：
- ✅ 记录功能级别的变更
- ✅ 说明变更原因和影响范围
- ✅ 保持文档简洁但完整

### 错误 3：文档位置不当
**症状**：信息散落在多个文件中

**预防**：
- 产品相关 → `requirements.md`
- 技术相关 → `design.md`
- 数据相关 → `data_spec.md`
- 流程相关 → `task-workflow.md`

---

## 文档检查清单

### 代码提交前检查
- [ ] 是否修改了功能逻辑？→ 更新 `requirements.md`
- [ ] 是否变更了数据模型？→ 更新 `data_spec.md`
- [ ] 是否调整了技术架构？→ 更新 `design.md`
- [ ] 是否统一了术语？→ 更新 `requirements.md` 和 `product-philosophy.md`
- [ ] 是否发现了值得记录的问题？→ 更新 `issues-analysis.md`

### 文档 PR 检查
- [ ] 版本号已更新
- [ ] 更新日期已填写
- [ ] 更新日志已添加
- [ ] 相关章节已同步
- [ ] 格式和链接正确

---

## 文档同步示例

### 示例 1：术语变更

**代码变更**：
```swift
// EmotionTag.swift
enum EmotionTag: String {
    case lovestruck = "恋爱"  // ❌ 旧
    case grass = "种草"        // ✅ 新
}
```

**文档同步**：
1. `requirements.md`：更新情绪标签系统
2. `product-philosophy.md`：更新术语对照表
3. 提交信息：`docs: 「恋爱」改为「种草」`

### 示例 2：UI 文案统一

**代码变更**：
```swift
// WishListView.swift
Text("我的愿望")  // ❌ 旧
Text("清醒")      // ✅ 新
```

**文档同步**：
1. `requirements.md`：更新信息架构章节
2. `product-philosophy.md`：更新术语对照表和页面标题规范
3. 提交信息：`docs: 文案统一（愿望→清醒）`

### 示例 3：状态重设计

**代码变更**：
```swift
// WishDetailViewSimple.swift
Image(systemName: "xmark.circle.fill")  // ❌ 旧：红色叉叉
Image(systemName: "moon.zzz.fill")      // ✅ 新：紫色月亮
```

**文档同步**：
1. `requirements.md`：更新状态设计规范表格
2. `product-philosophy.md`：更新状态实现要点
3. 提交信息：`docs: 已睡眠状态改为紫色月亮图标`

---

## 工具支持

### 文档差异检查
```bash
# 检查文档变更
git diff .docs/
git diff .claude/
```

### 文档搜索
```bash
# 在文档中搜索术语
grep -r "愿望清单" .docs/
grep -r "恋爱" .claude/
```

---

**最后更新**: 2026-01-13
**维护者**: CoolDown 开发团队
