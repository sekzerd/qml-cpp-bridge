# qml-cpp-bridge

**English** | [简体中文](README-zh.md)

QML calls C++, returns asynchronously, GUI does not block.

```mermaid
sequenceDiagram
    participant QML
    participant EB as EventBridge (C++)
    participant Pool as QtConcurrent
    QML->>EB: invoke("onclick", "10")
    EB->>Pool: QtConcurrent::run
    EB-->>QML: returns "0"
    Pool->>EB: emit asyncFinished("onclick", "20") (after 5 s)
    EB-->>QML: callback on GUI thread
```

## Files

| File | Description |
| ---- | ----------- |
| `main.cpp` | engine + `register_bridge()` + loads `qrc:/main.qml` |
| `EventBridge.h/.cpp` | `Q_INVOKABLE invoke()`, `asyncFinished`, context property |
| `main.qml` | one `MButton`, one `Connections` |
| `MButton.qml` | button with hover animation, `clicked(string)` |
| `Worker.js` | `WorkerScript` |
| `qml.qrc` | packs QML/JS under the `/` prefix |
| `CMakeLists.txt` | Qt 5 Core/Quick/Concurrent |

## Build

Qt 5.12+, CMake 3.20+, C++11.

```bash
cmake -S . -B build -DCMAKE_PREFIX_PATH=/path/to/Qt/5.15.2/gcc_64
cmake --build build
./build/qml-cpp-bridge
```

**hello** → `ok`

## Bridge

```cpp
// main.cpp — before engine.load()
EventBridge::get_instance()->register_bridge(&engine);

// EventBridge.cpp — visible to every component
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

## Usage

One `Q_INVOKABLE` per operation, don't dispatch by event name:

```cpp
Q_INVOKABLE void loadUser(int id);       // starts the work
signals: void userLoaded(QVariantMap);   // delivers the result
```
