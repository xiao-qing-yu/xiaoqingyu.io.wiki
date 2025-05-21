# iOS闪退排查指南

## 闪退原因分析

iOS应用在KMM项目中闪退可能由以下原因导致：

1. **Koin依赖注入问题**：
   - 初始化字符串参数格式不正确
   - 找不到相应的依赖模块
   - 注入时机不正确

2. **ComposeApp框架加载问题**：
   - 缺少必要的framework
   - framework版本不兼容
   - 架构不匹配（模拟器vs真机）

3. **内存管理问题**：
   - Kotlin/Native内存泄漏
   - 循环引用

4. **异常处理不当**：
   - Kotlin代码中未捕获的异常
   - Swift和Kotlin交互边界的异常未处理

## 排查步骤

### 1. 查看崩溃日志

在Xcode中运行应用并查看崩溃日志，或使用以下命令查看设备日志：

```bash
xcrun simctl spawn booted log stream --predicate 'processImagePath contains "xiaoqingyu"'
```

### 2. 在iOS中添加异常捕获

在MainViewController中，我们已添加了异常捕获机制，这有助于防止未处理异常导致的闪退。

### 3. 验证Koin初始化

确保Koin在iOS应用启动时正确初始化：

```swift
// 使用简单字符串，避免String()包装
KoinSetupKt.doInitKoin(environment: "localtest") 
```

### 4. 检查Podfile配置

确保Podfile中正确引用了共享模块：

```ruby
pod 'MyCocoaPod', :path => '../shared'
```

### 5. 清理和重建

在遇到不明原因闪退时，尝试清理并重新构建项目：

```bash
./gradlew clean
./gradlew :shared:generateDummyFramework
pod update (在iosApp目录下)
cd /Users/linshaoqin/AndroidStudioProjects/xiaoqingyu/iosApp && 
  xcodebuild -workspace iosApp.xcworkspace -scheme iosApp -destination 'platform=iOS Simulator,name=iPhone 15' -verbose
```

## 调试技巧

1. **添加日志**：在关键位置添加println()语句
2. **使用兜底UI**：如我们添加的FallbackScreen，在异常时显示有用信息
3. **分步调试**：先确保简单UI能加载，再逐步加入复杂功能

## 已修复的问题

1. ✅ 修正Koin初始化中的字符串参数
2. ✅ 修复MainViewController中的App加载和异常处理
3. ✅ 添加FallbackScreen以显示错误信息
4. ✅ 更新Podfile配置确保正确引用共享模块

## 后续优化

1. 添加更详细的日志记录
2. 实现崩溃报告收集机制
3. 优化Compose UI在iOS上的渲染性能

希望以上修复能解决iOS应用闪退问题。如果仍遇到问题，请记录详细日志并继续按照排查步骤进行分析。
