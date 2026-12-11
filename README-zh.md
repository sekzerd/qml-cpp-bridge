# qml-cpp-bridge

[English](README.md) | **简体中文**

QML 调用 C++，异步返回，GUI 不阻塞。

```mermaid
sequenceDiagram
    participant QML
    participant EB as EventBridge (C++)
    participant Pool as QtConcurrent
    QML->>EB: invoke("onclick", "10")
    EB->>Pool: QtConcurrent::run
    EB-->>QML: return
    Pool->>EB: emit asyncFinished("onclick", "20")（5 秒后）
    EB-->>QML: callback GUI 线程
```

## 文件

| 文件                 | 描述                                                      |
| -------------------- | --------------------------------------------------------- |
| `main.cpp`           | 引擎 + `register_bridge()` + 加载 `qrc:/main.qml`         |
| `EventBridge.h/.cpp` | `Q_INVOKABLE invoke()`、`asyncFinished`、context property |
| `main.qml`           | 一个 `MButton`、一个 `Connections`                        |
| `MButton.qml`        | 带悬停动画的按钮，`clicked(string)`                       |
| `Worker.js`          | `WorkerScript`                                            |
| `qml.qrc`            | 打包 QML/JS 到 `/` 前缀                                   |
| `CMakeLists.txt`     | Qt 5 Core/Quick/Concurrent                                |

## 构建

Qt 5.12+、CMake 3.20+、C++11。

```bash
cmake -S . -B build -DCMAKE_PREFIX_PATH=/path/to/Qt/5.15.2/gcc_64
cmake --build build
./build/qml-cpp-bridge
```

**hello** → `ok`

## 桥接

```cpp
// main.cpp —— 在 engine.load() 之前
EventBridge::get_instance()->register_bridge(&engine);

// EventBridge.cpp —— 让所有组件可见
engine->rootContext()->setContextProperty("EventBridge", get_instance());

QString EventBridge::invoke(const QString& event, const QVariant& data) {
    QtConcurrent::run([=]() {
        auto res = data.toInt() * 2;
        QThread::msleep(5000);
        emit asyncFinished(event, QString::number(res));
    });
    return "0";
}
```

```qml
onClicked: EventBridge.invoke("onclick", "10")

Connections {
    target: EventBridge
    function onAsyncFinished(event, result) { console.log(event, result) }
}
```

## 使用示例

一个操作一个 `Q_INVOKABLE`，别靠事件名分发：

```cpp
Q_INVOKABLE void loadUser(int id);       // 发起任务
signals: void userLoaded(QVariantMap);   // 送回结果
```
