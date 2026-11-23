On the other hand, if your class has as data member an object of a class without a default constructor, you have to use the ctor-initializer to properly construct that object. For example, take the following SpreadsheetCell class:

```
class SpreadsheetCell
{
    public:
        SpreadsheetCell(double d);
};
```

This class only has one explicit constructor accepting a double and does not include a default constructor. You can use this class as a data member of another class as follows:

```
class SomeClass
{
    public:
        SomeClass();
    private:
        SpreadsheetCell mCell;
};
```

And you can implement the SomeClass constructor as follows:

```
SomeClass : SomeClass() { }
```

However, with this implementation, the code does not compile. The compiler does not know how to initialize the mCell data member of SomeClass because it does not have a default constructor.

You have to initialize the mCell data member in the ctor-initializer as follows:

```
SomeClass : SomeClass() : mCell(1.0) { }
```

> NOTE Ctor-initializers allow initialization of data members at the time of their creation.

Some programmers prefer to assign initial values in the body of the constructor, even though this might be less efficient. However, several data types must be initialized in a ctor-initializer or with an in-class initializer. The following table summarizes them:

| DATA TYPE | EXPLANATION |
|---|---|
| const data members | You cannot legally assign a value to a const variable after it is created. Any value must be supplied at the time of creation. |
| Reference data members | References cannot exist without referring to something. |
| Object data members for which there is no default constructor | C++ attempts to initialize member objects using a default constructor. If no default constructor exists, it cannot initialize the object. |
| Base classes without default constructors | These are covered in Chapter 10. |