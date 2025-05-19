# Koin 依赖注入文档

## 简介
Koin 是一个轻量级的依赖注入框架，专为 Kotlin 设计，支持多平台开发。它通过简单的 DSL（领域特定语言）来定义和管理依赖关系，适用于 Android、Kotlin Multiplatform 和其他 JVM 项目。

## 项目中 Koin 的使用

### 1. 添加依赖
确保在 `composeApp/build.gradle.kts` 中添加以下依赖：

```kotlin
implementation(libs.koin.core) // Koin 核心库
implementation(libs.koin.android) // Android 支持
implementation(libs.koin.androidx.compose) // Jetpack Compose 支持
```

### 2. 定义模块
在 Koin 中，模块是用来声明依赖的地方。以下是一个示例模块：

```kotlin
val appModule = module {
    single { HttpClient(CIO) } // 定义单例 HttpClient
    viewModel { SigninViewModel(get()) } // 注入 SigninViewModel
    viewModel { SignupViewModel(get()) } // 注入 SignupViewModel
}
```

### 3. 初始化 Koin
在应用程序启动时初始化 Koin。例如：

```kotlin
class MyApplication : Application() {
    override fun onCreate() {
        super.onCreate()
        startKoin {
            androidContext(this@MyApplication)
            modules(appModule) // 加载模块
        }
    }
}
```

### 4. 在 Composable 中使用依赖
通过 `koinViewModel()` 注入 ViewModel：

```kotlin
@Composable
fun UserRootScreen() {
    val signinViewModel: SigninViewModel = koinViewModel()
    val signupViewModel: SignupViewModel = koinViewModel()

    // 使用 ViewModel 的逻辑
}
```

## 参考链接
- [Koin 官方文档](https://insert-koin.io/)
- [Koin Compose Multiplatform 示例](https://github.com/InsertKoinIO/koin-getting-started/tree/main/ComposeMultiplatform)
