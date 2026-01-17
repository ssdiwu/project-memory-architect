# Swift & SwiftUI 编码规范

## 语言版本
- Swift 5.9+
- iOS 17.0+ 最低支持

## 命名规范

### 类型命名
- **大驼峰**（PascalCase）：`class WishItem`, `struct EmotionTag`
- 枚举 case：**snake_case**，如 `case cooling = "cooling"`

### 变量命名
- **小驼峰**（camelCase）：`wishName`, `formattedDate`
- 布尔值：前缀 `is/has/should`，如 `isCompleted`, `hasChanges`

### 函数命名
- 驼峰命名，动词开头：`calculateDailyCost()`, `formatDate(_ date: Date)`

## 类型选择

### 优先级
1. **值类型优先**（struct） - 默认选择
2. **引用类型**（class） - 需要：
   - 引用语义
   - Objective-C 互操作
   - SwiftUI ObservableObject

### ViewModel 规范
```swift
@MainActor
final class WishViewModel: ObservableObject {
    @Published var wishes: [WishItem] = []

    func addWish(_ wish: WishItem) {
        // 实现
    }
}
```

## SwiftUI 最佳实践

### 属性包装器
- 可观察状态：`@Published`, `@State`, `@StateObject`
- 环境对象：`@EnvironmentObject`, `@Environment`
- 数据查询：`@Query`（SwiftData）
- 绑定：`@Binding`

### 修饰符顺序
```
布局 → 尺寸 → 样式 → 状态 → 手势
```

示例：
```swift
VStack {
    // 内容
}
.frame(maxWidth: .infinity)           // 布局
.padding()                            // 尺寸
.background(Color.blue)               // 样式
.disabled(isDisabled)                 // 状态
.onTapGesture { }                     // 手势
```

### 视图组件化
- 复杂组件提取为独立 `struct`
- 单一职责原则
- 避免深层嵌套（超过3层考虑提取）

## SwiftData 规范

### 模型定义
```swift
@Model
final class WishItem {
    var name: String
    var price: Double
    var createdAt: Date

    init(...) { }
}
```

### 计算属性
```swift
var formattedPrice: String {
    String(format: "¥%.2f", price)
}
```

## 并发编程

### 使用规则
- ViewModel 方法：`@MainActor`
- 异步操作：`async/await`
- 后台任务：`Task.detached` 或 `Task { @MainActor in }`

### 示例
```swift
@MainActor
func loadData() async {
    let data = await fetchFromAPI()
    self.items = data
}
```

## 日期格式规范（重要）

### 用户可见日期
```swift
// ✅ 正确：中文格式
private var chineseFormattedDate: String {
    let formatter = DateFormatter()
    formatter.locale = Locale(identifier: "zh_CN")
    formatter.dateStyle = .medium
    return formatter.string(from: date)
}

// ❌ 错误：可能显示英文
Text(date, format: .dateTime.year().month().day())
```

### 动态时间获取
```swift
// ✅ 正确：动态获取
let today = Calendar.current.startOfDay(for: Date())

// ❌ 错误：硬编码
let fixedDate = Date(timeIntervalSince1970: 1234567890)
```

## 代码注释

### 需要注释的内容
- 业务逻辑的关键决策
- 复杂算法的说明
- 工作量（workaround）的标记
- 公共API的文档

### 注释风格
```swift
/// 计算日均持有成本
/// - Parameter days: 已拥有天数
/// - Returns: 日均成本（单位：元）
func calculateDailyCost(days: Int) -> Double {
    // 实现
}
```

## 货币处理

### 存储格式
- 价格用 **Double**（元）
- 统计用 **Int**（分）

### 显示格式
```swift
// 使用 NumberFormatter
let formatter = NumberFormatter()
formatter.numberStyle = .currency
formatter.currencyCode = "CNY"
formatter.locale = Locale(identifier: "zh_CN")
```

## 错误处理

### SwiftData 错误
```swift
do {
    try context.save()
} catch {
    print("Failed to save: \(error)")
}
```

### 网络错误
```swift
enum APIError: Error {
    case invalidURL
    case networkFailed
    case decodingFailed
}
```

## 性能优化

### 列表性能
```swift
// 使用 identifiable 提升性能
struct WishItem: Identifiable {
    let id = UUID()
    // ...
}
```

### 图片加载
- 使用 AsyncImage 处理远程图片
- 考虑缓存机制

## 安全规范

### 禁止硬编码
- ❌ API 密钥、Token
- ❌ 密码、敏感配置

### 输入验证
- 用户输入必须验证
- 使用 guard 语句早期返回

```swift
guard !name.isEmpty else {
    throw ValidationError.emptyName
}
```

---

**最后更新**: 2026-01-13
**维护者**: CoolDown 开发团队
