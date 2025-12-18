# DivKit 集成指南

## 项目概述

本项目已成功集成 DivKit，实现了 Server-Driven UI 功能。服务端可以动态生成 UI JSON，客户端接收后实时渲染。

## 已完成的集成

### 1. 服务端 (Server 模块)

#### 依赖添加
在 `gradle/libs.versions.toml` 中添加了 DivKit 版本：
```toml
divkit = "32.31.0"
divkit-json-builder-kotlin = { group = "com.yandex.div", name = "json-builder-kotlin", version.ref = "divkit" }
```

#### 核心文件
- **DivKitJsonBuilder.kt**: DivKit JSON 生成器
  - `createSimpleCard()`: 简单文本卡片
  - `createImageTextCard()`: 图文卡片
  - `createButtonCard()`: 可交互按钮卡片
  - `createListCard()`: 列表卡片

- **DivKitRoutes.kt**: Ktor 路由配置
  - `GET /api/divkit/simple`: 获取简单卡片
  - `GET /api/divkit/image-text`: 获取图文卡片
  - `GET /api/divkit/button`: 获取按钮卡片
  - `GET /api/divkit/list`: 获取列表卡片
  - `GET /api/divkit/personalized/{userId}`: 个性化 UI

#### 启用路由
在你的 Application.kt 中添加：
```kotlin
import com.lsq.xiaoqingyu.divkit.divKitRoutes

fun Application.module() {
    routing {
        divKitRoutes()
    }
}
```

### 2. Android/Compose Multiplatform 客户端

#### 依赖添加
在 `composeApp/build.gradle.kts` 的 androidMain 中：
```kotlin
implementation(libs.divkit.android)
implementation(libs.divkit.core)
```

#### 核心文件
- **DivKitRenderer.kt**: DivKit 渲染器，封装了 Android View
- **DivKitExampleScreen.kt**: 示例屏幕，展示如何使用

#### 使用方法
```kotlin
@Composable
fun MyScreen() {
    val context = LocalContext.current
    val jsonString = """{"card": {...}}"""  // 从服务器获取
    
    DivKitView(
        jsonString = jsonString,
        context = context,
        modifier = Modifier.fillMaxWidth()
    )
}
```

或使用完整示例屏幕：
```kotlin
DivKitExampleScreen(
    baseUrl = "http://localhost:8080",
    httpClient = yourHttpClient
)
```

### 3. Shared 模块

添加了 DivKit JSON 依赖用于数据模型共享：
```kotlin
implementation(libs.divkit.json)
```

## Flutter 集成说明

### Flutter DivKit 库

Flutter 有专门的 DivKit 实现，需要单独集成。

#### 第一步：添加依赖

在 `flutterapp/pubspec.yaml` 中添加：

```yaml
dependencies:
  flutter:
    sdk: flutter
  
  # DivKit for Flutter
  divkit: ^2.0.0
  
  # HTTP 请求库
  http: ^1.1.0
  
  # JSON 处理
  json_annotation: ^4.8.1

dev_dependencies:
  build_runner: ^2.4.6
  json_serializable: ^6.7.1
```

#### 第二步：安装依赖

```bash
cd flutterapp
flutter pub get
```

#### 第三步：创建 DivKit 渲染器

创建 `flutterapp/lib/divkit/divkit_renderer.dart`:

```dart
import 'package:flutter/material.dart';
import 'package:divkit/divkit.dart';
import 'package:http/http.dart' as http;
import 'dart:convert';

class DivKitRenderer extends StatefulWidget {
  final String jsonUrl;
  
  const DivKitRenderer({
    Key? key,
    required this.jsonUrl,
  }) : super(key: key);

  @override
  State<DivKitRenderer> createState() => _DivKitRendererState();
}

class _DivKitRendererState extends State<DivKitRenderer> {
  Map<String, dynamic>? divData;
  bool isLoading = true;
  String? error;

  @override
  void initState() {
    super.initState();
    loadDivKitJson();
  }

  Future<void> loadDivKitJson() async {
    try {
      final response = await http.get(Uri.parse(widget.jsonUrl));
      
      if (response.statusCode == 200) {
        setState(() {
          divData = json.decode(response.body);
          isLoading = false;
        });
      } else {
        setState(() {
          error = 'Failed to load: ${response.statusCode}';
          isLoading = false;
        });
      }
    } catch (e) {
      setState(() {
        error = 'Error: $e';
        isLoading = false;
      });
    }
  }

  @override
  Widget build(BuildContext context) {
    if (isLoading) {
      return const Center(child: CircularProgressIndicator());
    }

    if (error != null) {
      return Center(child: Text(error!));
    }

    if (divData == null) {
      return const Center(child: Text('No data'));
    }

    return DivKitView(
      data: divData!,
      onError: (error) {
        print('DivKit render error: $error');
      },
    );
  }
}
```

#### 第四步：使用示例

创建 `flutterapp/lib/divkit/divkit_example_screen.dart`:

```dart
import 'package:flutter/material.dart';
import 'divkit_renderer.dart';

class DivKitExampleScreen extends StatefulWidget {
  const DivKitExampleScreen({Key? key}) : super(key: key);

  @override
  State<DivKitExampleScreen> createState() => _DivKitExampleScreenState();
}

class _DivKitExampleScreenState extends State<DivKitExampleScreen> {
  String baseUrl = 'http://localhost:8080/api/divkit';
  String currentEndpoint = 'simple';

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('DivKit Example'),
      ),
      body: Column(
        children: [
          // 按钮区域
          Padding(
            padding: const EdgeInsets.all(16.0),
            child: Wrap(
              spacing: 8.0,
              runSpacing: 8.0,
              children: [
                ElevatedButton(
                  onPressed: () {
                    setState(() {
                      currentEndpoint = 'simple';
                    });
                  },
                  child: const Text('简单卡片'),
                ),
                ElevatedButton(
                  onPressed: () {
                    setState(() {
                      currentEndpoint = 'image-text';
                    });
                  },
                  child: const Text('图文卡片'),
                ),
                ElevatedButton(
                  onPressed: () {
                    setState(() {
                      currentEndpoint = 'button';
                    });
                  },
                  child: const Text('按钮卡片'),
                ),
                ElevatedButton(
                  onPressed: () {
                    setState(() {
                      currentEndpoint = 'list';
                    });
                  },
                  child: const Text('列表卡片'),
                ),
              ],
            ),
          ),
          
          // DivKit 渲染区域
          Expanded(
            child: DivKitRenderer(
              key: ValueKey(currentEndpoint),
              jsonUrl: '$baseUrl/$currentEndpoint',
            ),
          ),
        ],
      ),
    );
  }
}
```

#### 第五步：在主应用中使用

在 `flutterapp/lib/main.dart` 中添加路由：

```dart
import 'package:flutter/material.dart';
import 'divkit/divkit_example_screen.dart';

void main() {
  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({Key? key}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Flutter DivKit Demo',
      theme: ThemeData(
        primarySwatch: Colors.blue,
      ),
      home: const DivKitExampleScreen(),
    );
  }
}
```

### 高级配置

#### 自定义 Actions

```dart
DivKitView(
  data: divData!,
  customActionHandler: (action) {
    // 处理自定义动作
    if (action.url?.startsWith('custom://') ?? false) {
      // 执行自定义逻辑
      return true; // 返回 true 表示已处理
    }
    return false; // 返回 false 使用默认处理
  },
)
```

#### 图片加载配置

```dart
DivKitView(
  data: divData!,
  imageProvider: (imageUrl) {
    // 自定义图片加载逻辑
    return NetworkImage(imageUrl);
  },
)
```

## 测试步骤

### 1. 启动服务端
```bash
cd /Users/lsq/gitfile/xiaoqingyu
./gradlew server:run
```

### 2. 测试 API
```bash
# 简单卡片
curl http://localhost:8080/api/divkit/simple

# 图文卡片
curl "http://localhost:8080/api/divkit/image-text?title=测试&description=描述"

# 按钮卡片
curl "http://localhost:8080/api/divkit/button?text=点击我&url=https://example.com"

# 列表卡片
curl http://localhost:8080/api/divkit/list
```

### 3. 运行 Android/Compose 客户端
```bash
./gradlew composeApp:installDebug
```

### 4. 运行 Flutter 客户端
```bash
cd flutterapp
flutter run
```

## 架构优势

1. **统一的 UI 逻辑**: 服务端控制 UI，客户端只负责渲染
2. **跨平台一致性**: Android、iOS、Web、Flutter 都能渲染相同的 JSON
3. **动态更新**: 无需发版即可更新 UI
4. **A/B 测试**: 轻松实现不同用户看到不同的 UI
5. **个性化**: 根据用户数据动态生成 UI

## 注意事项

1. **网络依赖**: 确保客户端能访问服务端 API
2. **错误处理**: 添加合适的错误处理和降级方案
3. **缓存策略**: 考虑缓存 DivKit JSON 以提升性能
4. **版本兼容**: 注意 DivKit 版本在不同平台的兼容性
5. **性能优化**: 对于复杂 UI，注意 JSON 大小和渲染性能

## 进一步学习

- [DivKit 官方文档](https://divkit.tech/docs/en/)
- [DivKit GitHub](https://github.com/divkit/divkit)
- [DivKit Playground](https://divkit.tech/playground)
- [Flutter DivKit Package](https://pub.dev/packages/divkit)

## 问题排查

### 问题1: 渲染失败
- 检查 JSON 格式是否正确
- 查看客户端日志
- 使用 DivKit Playground 验证 JSON

### 问题2: 网络错误
- 确认服务端正在运行
- 检查 URL 配置
- 查看网络权限设置

### 问题3: 依赖冲突
- 确保使用相同的 DivKit 版本
- 清理并重新构建项目

## 联系与支持

如有问题，可以参考：
- DivKit Telegram 社区: https://t.me/divkit_community_en
- 项目 Issue Tracker
