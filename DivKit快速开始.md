# DivKit 集成快速开始

## 🎯 概述

本项目已成功集成 DivKit，实现了完整的 Server-Driven UI 架构：
- ✅ **Server**: 使用 Kotlin JSON Builder 生成 UI JSON
- ✅ **Android/CMP**: 使用 DivKit Android 库渲染 UI
- ✅ **Flutter**: 提供集成指南（需单独配置）

## 📦 已添加的依赖

### gradle/libs.versions.toml
```toml
divkit = "32.31.0"
divkit-android = { group = "com.yandex.div", name = "div", version.ref = "divkit" }
divkit-json-builder-kotlin = { group = "com.yandex.div", name = "json-builder-kotlin", version.ref = "divkit" }
divkit-core = { group = "com.yandex.div", name = "div-core", version.ref = "divkit" }
divkit-json = { group = "com.yandex.div", name = "div-json", version.ref = "divkit" }
```

## 🗂️ 创建的文件

### Server 端
- `server/src/main/kotlin/com/lsq/xiaoqingyu/divkit/DivKitJsonBuilder.kt` - JSON 生成器
- `server/src/main/kotlin/com/lsq/xiaoqingyu/divkit/DivKitRoutes.kt` - API 路由

### Android 端
- `composeApp/src/androidMain/kotlin/com/lsq/xiaoqingyu/divkit/DivKitRenderer.kt` - 渲染器
- `composeApp/src/androidMain/kotlin/com/lsq/xiaoqingyu/divkit/DivKitExampleScreen.kt` - 示例屏幕

### 文档
- `wiki/DivKit集成指南.md` - 完整集成指南

## 🚀 快速启动

### 1. 在 Server 端启用 DivKit 路由

编辑 `server/src/main/kotlin/com/lsq/xiaoqingyu/Application.kt`:

```kotlin
import com.lsq.xiaoqingyu.divkit.divKitRoutes

fun Application.module() {
    // ... 其他配置 ...
    
    routing {
        // 添加 DivKit 路由
        divKitRoutes()
        
        // ... 其他路由 ...
    }
}
```

### 2. 启动 Server

```bash
./gradlew server:run
```

### 3. 测试 API

```bash
# 简单卡片
curl http://localhost:8080/api/divkit/simple

# 图文卡片
curl "http://localhost:8080/api/divkit/image-text?title=测试标题&description=测试描述"
```

### 4. 在 Android 应用中使用

在你的 Compose 页面中：

```kotlin
import com.lsq.xiaoqingyu.divkit.DivKitExampleScreen

@Composable
fun MyApp() {
    // 使用示例屏幕（包含完整 UI）
    DivKitExampleScreen(
        baseUrl = "http://10.0.2.2:8080",  // Android 模拟器
        httpClient = yourHttpClient
    )
}
```

或者单独使用渲染器：

```kotlin
import com.lsq.xiaoqingyu.divkit.DivKitView
import androidx.compose.ui.platform.LocalContext

@Composable
fun MyCustomScreen() {
    val context = LocalContext.current
    val jsonString = """
        {
            "card": {
                "log_id": "sample_card",
                "states": [{
                    "state_id": 0,
                    "div": {
                        "type": "text",
                        "text": "Hello DivKit!"
                    }
                }]
            }
        }
    """
    
    DivKitView(
        jsonString = jsonString,
        context = context
    )
}
```

## 📱 可用的 API 端点

- `GET /api/divkit/simple` - 简单文本卡片
- `GET /api/divkit/image-text` - 图文卡片（支持参数：imageUrl, title, description）
- `GET /api/divkit/button` - 按钮卡片（支持参数：text, url）
- `GET /api/divkit/list` - 列表卡片
- `GET /api/divkit/personalized/{userId}` - 个性化卡片

## 🔧 自定义开发

### 创建新的卡片类型

在 `DivKitJsonBuilder.kt` 中添加新方法：

```kotlin
fun createMyCustomCard(): String {
    val card = context {
        div {
            // 使用 DivKit DSL 构建你的 UI
            divText {
                text = "我的自定义卡片"
                // ... 更多配置
            }
        }
    }
    return card.toJson()
}
```

### 添加新的 API 端点

在 `DivKitRoutes.kt` 中添加：

```kotlin
get("/my-custom-endpoint") {
    call.respondText(
        DivKitJsonBuilder.createMyCustomCard(),
        ContentType.Application.Json
    )
}
```

## 📚 Flutter 集成

详细的 Flutter 集成步骤请查看：
[wiki/DivKit集成指南.md](wiki/DivKit集成指南.md)

核心步骤：
1. 在 `pubspec.yaml` 添加 `divkit: ^2.0.0`
2. 创建 `DivKitRenderer` 组件
3. 从服务器加载 JSON 并渲染

## 🎨 DivKit 支持的组件

- **文本**: `divText` - 文本显示
- **图片**: `divImage` - 图片显示
- **容器**: `div` - 布局容器
- **按钮**: 带 actions 的任意组件
- **列表**: `divGallery`, `divPager`
- **输入**: `divInput`
- **状态**: `divState` - 多状态切换
- **动画**: 过渡动画
- 更多详见：https://divkit.tech/docs/en/

## 🔍 调试技巧

### 1. 验证 JSON 格式
使用 DivKit Playground: https://divkit.tech/playground

### 2. 查看网络请求
```bash
# Android
adb logcat | grep -i divkit

# Server 日志
查看 Ktor 日志输出
```

### 3. 常见问题

**问题**: JSON 渲染失败
- 检查 JSON 格式是否符合 DivKit 规范
- 确认 DivKit 版本兼容性

**问题**: 网络请求失败
- Android 模拟器使用 `10.0.2.2` 访问 localhost
- 真机测试确保在同一网络

**问题**: 依赖冲突
```bash
./gradlew clean
./gradlew --refresh-dependencies
```

## 📖 更多资源

- [完整集成指南](wiki/DivKit集成指南.md)
- [DivKit 官方文档](https://divkit.tech/docs/en/)
- [DivKit GitHub](https://github.com/divkit/divkit)
- [DivKit Playground](https://divkit.tech/playground)

## 🎯 下一步

1. ✅ 已完成依赖配置
2. ✅ 已创建示例代码
3. ⏭️ 在 Application.kt 中启用 divKitRoutes()
4. ⏭️ 运行测试验证功能
5. ⏭️ 根据需求定制 UI 卡片
6. ⏭️ Flutter 端按指南单独集成

---

**需要帮助？** 查看 [wiki/DivKit集成指南.md](wiki/DivKit集成指南.md) 获取详细说明。
