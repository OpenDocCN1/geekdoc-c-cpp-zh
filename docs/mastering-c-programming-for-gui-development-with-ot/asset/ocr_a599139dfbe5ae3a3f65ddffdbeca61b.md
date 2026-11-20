# Declaring Custom Signals

To declare a custom signal in your class, you utilize the signals keyword within the class definition. The syntax is straightforward:

```
C++

class MyClass : public QObject {
    Q_OBJECT // Necessary for signals and slots

public:
    // ... other class members ...

signals:
    void myCustomSignal(int value);
};
```

In this example, we declare a custom signal named myCustomSignal that carries an integer value. The signals keyword designates this function as a signal, and the Q_OBJECT macro is essential for enabling the Meta-Object Compiler (MOC) to process signals and slots in your class.