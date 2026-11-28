# # 11.8 Convert Constructors

**CONCEPT:** In addition to providing a means for the creation of objects, convert constructors provide a way for the compiler to convert a value of a given type to an object of the class.

A constructor that takes a single parameter of a type other than its class type can be regarded as converting its parameter into an object of its class. Such a constructor is called a _convert constructor_.

In addition to the function of creating objects of its class, a convert constructor provides the compiler with a way of performing implicit type conversions. Such type conversions will be performed by the compiler whenever a value of the constructor's parameter type is given where a value of the class type is expected.

As a simple example, consider the class

```
class IntClass
{
private:
    int value;
public:
    // Convert constructor from int
    IntClass(int intValue)
    {
        value = intValue;
    }
    int getValue() const { return value; }
};
```

Since the constructor IntClass(int) takes a single parameter of a type other than IntClass, it is a convert constructor.

Convert constructors are automatically invoked by the compiler whenever the context demands a class object but a value of constructor's parameter type is provided. This occurs in four different contexts:

+   1. An object of the class is initialized with a value of the convert constructor's parameter type: for example
+      `IntClass intObject = 23;`
+   
+   2. An object of the class is assigned a value of the convert constructor's parameter type: for example
+      `intObject = 24;`
+   
+   3. A function expecting a value parameter of the class type is instead passed a value of the constructor's parameter type. For example, we may define a function
+      `void printValue(IntClass x)`
+      `{`
+      `    cout << x.getValue();`
+      `}`