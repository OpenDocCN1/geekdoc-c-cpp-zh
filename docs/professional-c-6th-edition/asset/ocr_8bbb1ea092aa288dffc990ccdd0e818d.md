```
public:
    SpreadsheetCell(double initialValue);
    SpreadsheetCell(std::string_view initialValue);
}; // Remainder of the class definition omitted for brevity
```

Here is the implementation of the second constructor:

```
SpreadsheetCell::SpreadsheetCell(string_view initialValue)
{
    setString(initialValue);
}
```

Here is some code that uses the two different constructors:

```
SpreadsheetCell aThirdCell { "test" }; // Uses string-arg ctor
SpreadsheetCell aFourthCell { 4.4 }; // Uses double-arg ctor
auto aFifthCell { make_unique<SpreadsheetCell>("5.5") }; // string-arg ctor
print(*aThirdCell); // "", aThirdCell.getValue());
print(*aFourthCell: {}, aFourthCell.getValue());
print(*aFifthCell: {}, aFifthCell->getValue());
```

When you have multiple constructors, it is tempting to try to implement one constructor in terms of another. For example, you might want to call the double constructor from the string constructor as follows:

```
SpreadsheetCell::SpreadsheetCell(string_view initialValue)
{
    SpreadsheetCell(stringToDouble(initialValue));
}
```

That seems to make sense. After all, you can call normal class member functions from within other member functions. The code will compile, link, and run, but will not do what you expect! The explicit call to the SpreadsheetCell constructor actually creates a new temporary unnamed object of type SpreadsheetCell. It does not call the constructor for the object that you are supposed to be initializing.

However, all is not lost. C++ does support delegating constructors. These allow you to call other constructors of the same class from inside the ctor-initializer, but for this, you'll have to wait until later in this chapter after the introduction of ctor-initializers.

# Default Constructors

A default constructor is a constructor that requires no arguments. It is also called a zero-argument constructor.

# When You Need a Default Constructor

Consider arrays of objects. The act of creating an array of objects accomplishes two tasks: it allocates contiguous memory space for all the objects, and it calls the default constructor on each object. C++ fails to provide any syntax to tell the array creation code directly to call a different constructor. For example, if you do not define a default constructor for the SpreadsheetCell class, the following code does not compile:

```
SpreadsheetCell cells[3]; // FAILS compilation without default constructor
SpreadsheetCell* myCellp { new SpreadsheetCell[10] }; // Also FAILS
```