add some QMetaObjects to ObjectFactory::m_knownClasses from the constructor (which is possible because that container is protected). The base-class newObject() method is smart enough to handle the classes added by Customer provided they are properly registered in that container.

# EXAMPLE 16.6 src/libs/customer/customerfactory.cpp

```
```cpp
{ . . . }
```
```

```
```cpp
CustomerFactory::CustomerFactory(QObject* parent) : QObject(parent) {
    m_knownClasses["Customer"] = Customer::staticMetaObject;
    m_knownClasses["CustomerList"] = Customer::staticMetaObject;
}
```
```

# 16.1.3 qApp and Singleton Pattern

As discussed earlier, the Singleton pattern is a specialized factory used in situations where you wish to limit the number or type of instances created.

The CustomerFactory::instance() method, defined in Example 16.7, is an example of a singleton factory. It creates an object if needed, but only the first time that the method is called. On subsequent calls it always returns a pointer to the same object.

# EXAMPLE 16.7 src/libs/customer/customerfactory.cpp

```
```cpp
{ . . . }
```
```

```
```cpp
CustomerFactory* CustomerFactory::instance() {
    static CustomerFactory* retval = 0;
    if (retval == 0) retval = new CustomerFactory(qApp);
    return retval;
}
```
```

1 Ensures this object and all its children are cleaned up when the QApplication exits.

It is important when dealing with heap objects that you do not leave memory leaks behind. You can use QObject's parent-child relationship to help in this regard.

As mentioned earlier, qApp is a pointer to a singleton instance of QApplication, which was presumably created in main(). The QApplication instance exists precisely as long as the application is running.