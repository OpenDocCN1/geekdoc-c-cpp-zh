```
```cpp
class MyClass
{
    private:
    std::string mName;
};

int main()
{
    MyClass obj;
    return 0;
}
```
```

The embedded string object is created at the point where the MyClass object is created in the main() function and is destroyed when its containing object is destroyed.

It is often helpful to give variables initial values as you declare them, as in this example:

```
```cpp
int x = 0;
```
```

Similarly, you should give initial values to objects. You can provide this functionality by declaring and writing a special method called a constructor, in which you can perform initialization work for the object. Whenever an object is created, one of its constructors is executed.

> NOTE C++ programmers sometimes call a constructor a ctor.

# Writing Constructors

Syntactically, a constructor is specified by a method name that is the same as the class name. A constructor never has a return type and may or may not have parameters. A constructor that can be called without any arguments is called a default constructor. This can be a constructor that does not have any parameters, or a constructor for which all parameters have default values. There are certain contexts in which you may have to provide a default constructor and you will get compilation errors if you have not provided one. Default constructors are discussed later in this chapter.

Here is a first attempt at adding a constructor to the SpreadsheetCell class:

```
```cpp
class SpreadsheetCell
{
    public:
    SpreadsheetCell(double initialValue);
    // Remainder of the class definition omitted for brevity
};
```
```

Just as you must provide implementations for normal methods, you must provide an implementation for the constructor:

```
```cpp
SpreadsheetCell::SpreadsheetCell(double initialValue)
{
    setValue(initialValue);
}
```
```

The SpreadsheetCell constructor is a member of the SpreadsheetCell class, so C++ requires the normal SpreadsheetCell:: scope resolution before the constructor name. The constructor name