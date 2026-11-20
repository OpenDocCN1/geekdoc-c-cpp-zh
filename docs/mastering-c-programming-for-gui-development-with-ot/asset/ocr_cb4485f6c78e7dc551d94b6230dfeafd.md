In this QML snippet, we import the com.mycompany.mymodule module and instantiate a MyClass object, setting its myProperty to 42.

# Embedding C++ Objects into QML

Qt also allows you to embed C++ objects directly into the context of QML components using context properties. This enables you to inject data or functionality from C++ into QML, facilitating seamless integration and communication between the two.

```
```cpp
QQmlApplicationEngine engine;
MyClass* myObject = new MyClass;
engine.rootContext()->setContextProperty("myObject", myObject);
engine.load(QUrl(QStringLiteral("qrc:/main.qml")));
```
```

In this C++ code, we create a MyClass object and set it as a context property named myObject . This makes the myObject accessible within the QML environment.

```
QML
```