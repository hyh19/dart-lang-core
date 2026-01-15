# Dart Logging 包详解

## 概述

Dart Logging 包是 Dart 生态系统中的核心日志记录库，为 Dart 应用程序提供结构化的日志记录功能。虽然它不是 Flutter 专有的包，但在 Flutter 开发中被广泛使用，用于记录应用程序的运行状态、调试信息和错误追踪。

## 核心概念

### Logger（日志记录器）

Logger 是日志记录的核心类，每个 Logger 实例都有一个唯一的名称，用于标识日志消息的来源。

```dart
final log = Logger('MyClassName');
```

**核心特性：**

- **层级结构**：Logger 支持父子关系，子 Logger 可以继承父 Logger 的配置
- **级别控制**：每个 Logger 可以设置不同的日志级别
- **事件流**：通过 `onRecord` 流监听日志记录

### LogRecord（日志记录）

LogRecord 是日志消息的数据结构，包含以下重要属性：

```dart
class LogRecord {
  final Level level;        // 日志级别
  final String message;     // 日志消息
  final String loggerName;  // Logger 名称
  final DateTime time;      // 时间戳
  final Object? error;      // 错误对象
  final StackTrace? stackTrace; // 堆栈跟踪
  final Zone? zone;         // 执行区域
}
```

### Level（日志级别）

Dart Logging 定义了 9 个标准的日志级别，从高到低：

```dart
class Level {
  static const Level OFF = Level('OFF', 2000);      // 关闭所有日志
  static const Level SHOUT = Level('SHOUT', 1200);  // 最高优先级
  static const Level SEVERE = Level('SEVERE', 1000); // 严重错误
  static const Level WARNING = Level('WARNING', 900); // 警告
  static const Level INFO = Level('INFO', 800);       // 信息
  static const Level CONFIG = Level('CONFIG', 700);   // 配置信息
  static const Level FINE = Level('FINE', 500);       // 详细
  static const Level FINER = Level('FINER', 400);     // 更详细
  static const Level FINEST = Level('FINEST', 300);   // 最详细
}
```

## 基本使用流程

### 1. 初始化配置

在使用日志之前，需要配置根 Logger 的级别和监听器：

```dart
void setupLogging() {
  // 设置日志级别
  Logger.root.level = Level.ALL;

  // 添加日志监听器
  Logger.root.onRecord.listen((record) {
    print('${record.level.name}: ${record.time}: ${record.message}');
  });
}
```

### 2. 创建 Logger 实例

```dart
class UserService {
  static final Logger _log = Logger('UserService');

  Future<User> getUser(String id) async {
    _log.info('正在获取用户: $id');

    try {
      final user = await _fetchUser(id);
      _log.fine('成功获取用户: ${user.name}');
      return user;
    } catch (e, stackTrace) {
      _log.severe('获取用户失败', e, stackTrace);
      rethrow;
    }
  }
}
```

### 3. 记录不同类型的消息

```dart
class DataProcessor {
  static final Logger _log = Logger('DataProcessor');

  void processData(List<String> data) {
    _log.info('开始处理 ${data.length} 条数据');

    for (var item in data) {
      if (item.isEmpty) {
        _log.warning('发现空数据项，跳过处理');
        continue;
      }

      try {
        _processItem(item);
        _log.fine('成功处理数据项: $item');
      } catch (e) {
        _log.severe('处理数据项失败: $item', e);
      }
    }

    _log.config('数据处理完成');
  }
}
```

## 高级配置

### 层级日志记录

启用层级日志记录后，可以为不同的 Logger 设置不同的配置：

```dart
void setupHierarchicalLogging() {
  // 启用层级日志记录
  hierarchicalLoggingEnabled = true;

  // 根 Logger 配置
  Logger.root.level = Level.WARNING;
  Logger.root.onRecord.listen((record) {
    print('[ROOT] ${record.level.name}: ${record.message}');
  });

  // 特定 Logger 配置
  final authLogger = Logger('AuthService');
  authLogger.level = Level.FINE;
  authLogger.onRecord.listen((record) {
    print('[AUTH] ${record.level.name}: ${record.message}');
  });

  // 这个 Logger 继承根 Logger 的配置
  final userLogger = Logger('UserService');
  // userLogger.level 默认为继承根 Logger 的 WARNING 级别
}
```

### 自定义日志处理器

创建自定义的日志处理器来处理不同的日志级别：

```dart
class CustomLogHandler {
  static void setup() {
    Logger.root.onRecord.listen((record) {
      // 根据级别使用不同的输出方式
      switch (record.level) {
        case Level.SEVERE:
        case Level.SHOUT:
          _logToErrorSystem(record);
          break;
        case Level.WARNING:
          _logToWarningSystem(record);
          break;
        case Level.INFO:
        case Level.CONFIG:
          _logToInfoSystem(record);
          break;
        default:
          _logToDebugSystem(record);
      }
    });
  }

  static void _logToErrorSystem(LogRecord record) {
    // 发送到错误监控系统
    print('ERROR: ${record.message}');
  }

  static void _logToWarningSystem(LogRecord record) {
    // 发送到警告监控系统
    print('WARN: ${record.message}');
  }

  static void _logToInfoSystem(LogRecord record) {
    // 发送到信息日志系统
    print('INFO: ${record.message}');
  }

  static void _logToDebugSystem(LogRecord record) {
    // 只在调试模式下输出
    if (kDebugMode) {
      print('DEBUG: ${record.message}');
    }
  }
}
```

## 在 Flutter 中的应用

### Flutter 应用程序中的日志配置

```dart
import 'package:flutter/foundation.dart';
import 'package:logging/logging.dart';

void setupFlutterLogging() {
  Logger.root.level = kDebugMode ? Level.FINE : Level.INFO;

  Logger.root.onRecord.listen((record) {
    final message = '${record.level.name}: ${record.time}: ${record.message}';

    // 在 Flutter 中，我们可以根据平台使用不同的输出方式
    if (kIsWeb) {
      // Web 平台使用 console
      // ignore: avoid_print
      print(message);
    } else {
      // 移动平台可以考虑使用文件日志或其他方式
      // ignore: avoid_print
      print(message);
    }

    // 记录错误和堆栈跟踪
    if (record.error != null) {
      // ignore: avoid_print
      print('Error: ${record.error}');
    }
    if (record.stackTrace != null) {
      // ignore: avoid_print
      print('StackTrace: ${record.stackTrace}');
    }
  });
}
```

### 在 Flutter Widget 中的使用

```dart
class MyWidget extends StatefulWidget {
  const MyWidget({super.key});

  @override
  State<MyWidget> createState() => _MyWidgetState();
}

class _MyWidgetState extends State<MyWidget> {
  static final Logger _log = Logger('MyWidget');

  @override
  void initState() {
    super.initState();
    _log.fine('MyWidget 初始化');
  }

  Future<void> _loadData() async {
    _log.info('开始加载数据');

    try {
      final data = await _fetchData();
      _log.fine('数据加载成功，共 ${data.length} 条记录');
      setState(() {
        // 更新状态
      });
    } catch (e, stackTrace) {
      _log.severe('数据加载失败', e, stackTrace);
      // 显示错误提示
    }
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('我的应用')),
      body: Center(
        child: ElevatedButton(
          onPressed: _loadData,
          child: const Text('加载数据'),
        ),
      ),
    );
  }
}
```

## 日志级别选择指南

| 级别 | 建议使用场景 |
|------|-------------|
| SHOUT | 紧急情况，需要立即处理 |
| SEVERE | 严重错误，可能导致应用崩溃 |
| WARNING | 警告，需要注意但不影响正常运行 |
| INFO | 重要信息，如用户操作、状态变化 |
| CONFIG | 配置相关信息 |
| FINE | 调试信息，帮助理解程序流程 |
| FINER | 更详细的调试信息 |
| FINEST | 最详细的调试信息，通常用于排查复杂问题 |

## 最佳实践

### 1. Logger 命名规范

```dart
// 推荐：使用类名作为 Logger 名称
class UserRepository {
  static final Logger _log = Logger('UserRepository');
}

// 推荐：使用功能模块名称
class AuthService {
  static final Logger _log = Logger('AuthService');
}

// 不推荐：使用泛化名称
final log = Logger('MyLogger');
```

### 2. 避免在性能敏感代码中使用复杂字符串操作

```dart
// 不推荐：每次都进行字符串拼接
log.fine('处理用户 $userId 的订单 $orderId');

// 推荐：使用惰性求值
log.fine(() => '处理用户 $userId 的订单 $orderId');
```

### 3. 正确处理异常

```dart
try {
  await riskyOperation();
} catch (e, stackTrace) {
  // 推荐：同时记录异常和堆栈跟踪
  log.severe('操作失败', e, stackTrace);
}
```

### 4. 在生产环境中控制日志输出

```dart
void setupProductionLogging() {
  // 生产环境使用更高的日志级别
  Logger.root.level = Level.WARNING;

  // 可以考虑将日志发送到远程监控服务
  Logger.root.onRecord.listen((record) {
    // 发送到日志聚合服务
    _sendToLogService(record);
  });
}
```

## 常见问题和解决方案

### 问题 1：日志没有输出

**可能原因：**

- 日志级别设置过高
- 没有配置监听器
- Logger 名称不匹配

**解决方案：**

```dart
// 确保级别设置正确
Logger.root.level = Level.ALL;

// 确保有监听器
Logger.root.onRecord.listen((record) {
  print(record.message);
});

// 检查 Logger 名称
final log = Logger('MyLogger'); // 确保名称正确
```

### 问题 2：性能问题

**可能原因：**

- 在循环中记录过多日志
- 字符串拼接开销大

**解决方案：**

```dart
// 使用惰性求值
for (var item in items) {
  log.finest(() => '处理项目: $item'); // 只在需要时求值
}

// 或者使用条件检查
if (log.isLoggable(Level.FINE)) {
  log.fine('详细信息: ${expensiveOperation()}');
}
```

## 架构图解

以下流程图展示了 Dart Logging 的完整工作流程：

```mermaid
flowchart TD
    A["应用程序代码"] --> B["创建 Logger 实例"]
    B --> C["记录日志消息"]
    C --> D["检查日志级别"]
    D --> E{"级别是否足够？"}
    E -->|是| F["创建 LogRecord"]
    E -->|否| G["忽略消息"]
    F --> H["发送到 onRecord 流"]
    H --> I["日志处理器"]
    I --> J["格式化输出"]
    J --> K["输出到控制台/文件/远程服务"]
```

以下时序图展示了层级日志记录的工作方式：

```mermaid
sequenceDiagram
    participant App
    participant ChildLogger
    participant RootLogger
    participant Handler

    App->>ChildLogger: log.info("消息")
    ChildLogger->>ChildLogger: 检查自身级别
    ChildLogger->>RootLogger: 级别不足，向上查找
    RootLogger->>RootLogger: 检查根级别
    RootLogger->>Handler: 级别匹配，触发处理器
    Handler->>Handler: 处理日志记录
```

## 总结

Dart Logging 包提供了一个强大而灵活的日志记录解决方案：

**优点：**

- 结构化的日志记录
- 灵活的配置选项
- 层级日志支持
- 良好的性能表现
- 与 Flutter 生态系统完美集成

**适用场景：**

- Flutter 应用程序开发
- Dart 服务器端应用
- 任何需要结构化日志记录的 Dart 项目

**注意事项：**

- 生产环境应合理设置日志级别
- 注意性能敏感场景下的日志记录开销
- 考虑将日志输出到合适的目标（如文件、远程服务）

通过合理使用 Dart Logging 包，可以大大提高应用程序的可维护性和调试效率。
