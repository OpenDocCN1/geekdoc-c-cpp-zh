
friend classes and methods are easy to abuse; they allow you to violate the principle of abstraction by exposing internals of your class to other classes or functions. Thus, you should use them only in limited circumstances such as operator overloading because in that case you need access to protected and private members, as discussed in the next section.

## OPERATOR OVERLOADING

You often want to perform operations on objects, such as adding them, comparing them, or streaming them to or from files. For example, spreadsheets are really only useful when you can perform arithmetic actions on them, such as summing an entire row of cells.

## Example: Implementing Addition for SpreadsheetCells

In true object-oriented fashion, SpreadsheetCell objects should be able to add themselves to other SpreadsheetCell objects. Adding a cell to another cell produces a third cell with the result. It doesn’t change either of the original cells. The meaning of addition for SpreadsheetCells is the addition of the values of the cells. The string representations are ignored.

## First Attempt: The add Method

You can declare and define an add() method for your SpreadsheetCell class like this:

```
class SpreadsheetCell
{
public:
// Omitted for brevity
// SpreadsheetCell add(const SpreadsheetCell& cell) const;
// Omitted for brevity
};
```

Code snippet from OperatorOverloading/AddFirstAttempt/SpreadsheetCell.h

This method adds two cells together, returning a new third cell whose value is the sum of the first two. It is declared const and takes a reference to a const SpreadsheetCell because add() does not change either the source cells. It returns a const SpreadsheetCell because you don’t want users to change the return value. They should just assign it to another object. add() is a method, so it is called on one object and passed another. Here is the implementation:

```
const SpreadsheetCell SpreadsheetCell::add(const SpreadsheetCell& cell) const
{
SpreadsheetCell newCell;
newCell.set(mValue + cell.mValue); // update mValue and mString
return newCell;
}
```

Code snippet from OperatorOverloading/AddFirstAttempt/SpreadsheetCell.cpp

Note that the implementation creates a new SpreadsheetCell called newCell and returns a copy of that cell. You might be tempted to return a reference to the cell instead. However, that will not work because as soon as the add() method ends and newCell goes out of scope it will be destroyed. The reference that you returned will then be a dangling reference.

You can use the add() method like this:

```
SpreadsheetCell myCell(4), anotherCell(5);
SpreadsheetCell aThirdCell = myCell.add(anotherCell);
```

That works, but it's a bit clumsy. You can do better.

## Second Attempt: Overloaded operator+ as a Method

It would be convenient to be able to add two cells with the plus sign the way that you add two ints or two doubles. Something like this:

```
SpreadsheetCell myCell(4), anotherCell(5);
SpreadsheetCell aThirdCell = myCell + anotherCell;
```

C++ allows you to write your own version of the plus sign, called the addition operator, to work correctly with your classes. To do that you write a method with the name operator+ that looks like this:

```
class SpreadsheetCell
{
public:
    // Omitted for brevity
    const SpreadsheetCell operator+(const SpreadsheetCell& cell) const;
    // Omitted for brevity
};
```

> You are allowed to write spaces between operator and the plus sign. For example, instead of writing operator+, you can write operator + . This is true for all operators. This book adopts the style without spaces.

The definition of the method is identical to the implementation of the add() method:

```
const SpreadsheetCell
SpreadsheetCell::operator+(const SpreadsheetCell& cell) const
{
SpreadsheetCell newCell;
newCell.set(mValue + cell.mValue); // update mValue and mString.
return newCell;
}
```

Code snippet from OperatorOverloading/AddSecondAttempt/SpreadsheetCell.cpp

Now you can add two cells together using the plus sign as shown previously.

This syntax takes a bit of getting used to. Try not to worry too much about the strange method name operator+ – it's just a name like foo or add. In order to understand the rest of the syntax, it helps to understand what's really going on. When your C++ compiler parses a program and encounters an operator, such as +, -, *, or <, it tries to find a function or method with the name operator+, operator-, operator*, or operator<, respectively, that takes the appropriate parameters. For example, when the compiler sees the following line, it tries to find either a method in the SpreadsheetCell class named operator+ that takes another SpreadsheetCell object or a global function named operator+ that takes two SpreadsheetCell objects:

```
SpreadsheetCell aThirdCell = myCell + anotherCell;
```

Note that there's no requirement that operator+ takes a parameter that is an object of the same type as the class for which it's written. You could write an operator+ for SpreadsheetCells that takes a Spreadsheet to add to the SpreadsheetCell. That wouldn't make sense to the programmer, but the compiler would allow it.

Note also that you can give operator+ any return value you want. Operator overloading is a form of function overloading, and recall that function overloading does not look at the return type of the function.

## Implicit Conversions

Surprisingly, once you've written the operator+ shown earlier, not only can you add two cells together, you can also add a cell to a string, a double, or an int!

![](img/54b594caaf7430c479dc1b5dd490a4e6_230_0.png)

```
SpreadsheetCell myCell(4), aThirdCell;
string str = "hello";
aThirdCell = myCell + str;
aThirdCell = myCell + 5;
aThirdCell = myCell + 5.6;
aThirdCell = myCell + 4;
```

Code snippet from OperatorOverloading/AddSecondAttempt/SpreadsheetCellTest.cpp

The reason this code works is that the compiler does more to try to find an appropriate operator+ than just look for one with the exact types specified. The compiler also tries to find an appropriate conversion for the types so that an operator+ can be found. Constructors that take a type in question are appropriate converters. In the preceding example, when the compiler sees a SpreadsheetCell trying to add itself to a double, it finds the SpreadsheetCell constructor that takes a double and constructs a temporary SpreadsheetCell object to pass to operator+. Similarly, when the compiler sees the line trying to add a SpreadsheetCell to a string, it calls the string SpreadsheetCell constructor to create a temporary SpreadsheetCell to pass to operator+.

This implicit conversion behavior is usually convenient. However, in the preceding example, it doesn't really make sense to add a SpreadsheetCell to a string. You can prevent the implicit construction of a SpreadsheetCell from a string by marking that constructor with the explicit keyword:

```
class SpreadsheetCell
{
public:
    SpreadsheetCell();
    SpreadsheetCell(double initialValue);
    explicit SpreadsheetCell(const string& initialValue);
    SpreadsheetCell(const SpreadsheetCell& src);
    SpreadsheetCell& operator=(const SpreadsheetCell& rhs);
    // Remainder omitted for brevity
};
```

Code snippet from OperatorOverloading/AddSecondAttempt/SpreadsheetCell.h

The explicit keyword goes only in the class definition, and only makes sense when applied to constructors with exactly one argument.

The selection of an implicit constructor might be inefficient, because temporary objects must be created. To avoid implicit construction for adding a double, you could write a second operator+ as follows:

```
const SpreadsheetCell SpreadsheetCell::operator+(double rhs) const
{
    return SpreadsheetCell(mValue + rhs);
}
```

Code snippet from OperatorOverloading/AddSecondAttempt/SpreadsheetCell.cpp

Note also that this demonstrates that you don't need to create a variable to return a value.

## Third Attempt: Global operator+

Implicit conversions allow you to use an operator+ method to add your SpreadsheetCell objects to ints and doubles. However, the operator is not commutative, as shown in the following code:

```
aThirdCell = myCell + 4;      // Works fine.
aThirdCell = myCell + 5.6;    // Works fine.
aThirdCell = 4 + myCell;      // FAILS TO COMPILE!
aThirdCell = 5.6 + myCell;    // FAILS TO COMPILE!
```

Code snippet from OperatorOverloading/AddSecondAttempt/SpreadsheetCell.Test.cpp

The implicit conversion works fine when the SpreadsheetCell object is on the left of the operator, but doesn't work when it's on the right. Addition is supposed to be commutative, so something is wrong here. The problem is that the operator+ method must be called on a SpreadsheetCell object, and that object must be on the left-hand side of the operator+. That's just the way the C++
