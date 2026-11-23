

language is defined. So, there's no way you can get the above code to work with an `operator+` method.

However, you can get it to work if you replace the in-class `operator+` with a global `operator+` function that is not tied to any particular object. The function looks like this:

![](img/54b594caaf7430c479dc1b5dd490a4e6_232_0.png)

```cpp
const SpreadsheetCell operator+(const SpreadsheetCell& lhs,
                                const SpreadsheetCell& rhs)
{
    SpreadsheetCell newCell;
    newCell.set(lhs.mValue + rhs.mValue); // update mValue and mString.
    return newCell;
}
```

Code snippet from OperatorOverloading/SpreadsheetCell.cpp

Now all four of the addition lines work as you expect:

![](img/54b594caaf7430c479dc1b5dd490a4e6_232_1.png)

```
aThirdCell = myCell + 4;    // Works fine.
aThirdCell = myCell + 5.6;  // Works fine.
aThirdCell = 4 + myCell;    // Works fine.
aThirdCell = 5.6 + myCell;  // Works fine.
```

Code snippet from OperatorOverloading/SpreadsheetCellTest.cpp

Note that the implementation of the global `operator+` accesses protected data members of `SpreadsheetCell` objects. Therefore, it must be a friend function of the `SpreadsheetCell` class:

![](img/54b594caaf7430c479dc1b5dd490a4e6_232_2.png)

```cpp
class SpreadsheetCell
{
public:
    // Omitted for brevity
    friend const SpreadsheetCell operator+(const SpreadsheetCell& lhs,
                                            const SpreadsheetCell& rhs);
    // Omitted for brevity
};
```

Code snippet from OperatorOverloading/SpreadsheetCell.h

You might be wondering what happens if you write the following code:

![](img/54b594caaf7430c479dc1b5dd490a4e6_232_3.png)

```
aThirdCell = 4.5 + 5.5;
```

Code snippet from OperatorOverloading/SpreadsheetCellTest.cpp

It compiles and runs, but it's not calling the `operator+` you wrote. It does normal `double` addition of 4.5 and 5.5, which results in the following intermediate statement:

```
aThirdCell = 10;
```

To make this assignment work, there should be a SpreadsheetCell object on the right-hand side. The compiler will discover a user-defined constructor that takes a double, will use this constructor to implicitly convert the double value into a temporary SpreadsheetCell object, and will then call the assignment operator.

## Overloading Arithmetic Operators

Now that you understand how to write operator+, the rest of the basic arithmetic operators are straightforward. Here are declarations of -, *, and / (you can also overload %, but it doesn't make sense for the double values stored in SpreadsheetCells):

```cpp
class SpreadsheetCell
{
public:
// Omitted for brevity
friend const SpreadsheetCell operator+(const SpreadsheetCell& lhs,
const SpreadsheetCell& rhs);

friend const SpreadsheetCell operator-(const SpreadsheetCell& lhs,
const SpreadsheetCell& rhs);

friend const SpreadsheetCell operator*(const SpreadsheetCell& lhs,
const SpreadsheetCell& rhs);

friend const SpreadsheetCell operator/(const SpreadsheetCell& lhs,
const SpreadsheetCell& rhs);

// Omitted for brevity
};
```

Code snippet from OperatorOverloading/SpreadsheetCell.h

Here are the implementations. The only tricky aspect is remembering to check for division by zero. This implementation throws an exception if division by zero is detected:

```cpp
const SpreadsheetCell operator-(const SpreadsheetCell& lhs,
const SpreadsheetCell& rhs)
{
SpreadsheetCell newCell;
newCell.set(lhs.mValue - rhs.mValue); // update mValue and mString.
return newCell;
}

const SpreadsheetCell operator*(const SpreadsheetCell& lhs,
const SpreadsheetCell& rhs)
{
SpreadsheetCell newCell;
newCell.set(lhs.mValue * rhs.mValue); // update mValue and mString.
return newCell;
}

const SpreadsheetCell operator/(const SpreadsheetCell& lhs,
const SpreadsheetCell& rhs)
{
if (rhs.mValue == 0)
throw invalid_argument("Divide by zero.");
SpreadsheetCell newCell;
newCell.set(lhs.mValue / rhs.mValue); // update mValue and mString
return newCell;
}
```

Code snippet from OperatorOverloading/SpreadsheetCell.cpp

C++ does not require you to actually implement multiplication in operator*, division in operator/, and so on. You could implement multiplication in operator/, division in operator+, and so forth. However, that would be extremely confusing, and there is no good reason to do so except as a practical joke. Whenever possible, stick to the commonly used operator meanings in your implementations.

> In C++, you cannot change the precedence of operators. For example, * and / are always evaluated before + and -. The only thing user-defined operators can do is specify the implementation once the precedence of operations has been determined.

### Overloading the Arithmetic Shortcut Operators

In addition to the basic arithmetic operators, C++ provides shorthand operators such as += and -=. You might assume that writing operator+ for your class provides operator+= also. No such luck. You have to overload the shorthand arithmetic operators explicitly. These operators differ from the basic arithmetic operators in that they change the object on the left-hand side of the operator instead of creating a new object. A second, subtler, difference is that, like the assignment operator, they generate a result that is a reference to the modified object.

The arithmetic operators always require an object on the left-hand side, so you should write them as methods, not as global functions. Here are the declarations for the SpreadsheetCell class:

![](img/54b594caaf7430c479dc1b5dd490a4e6_234_0.png)

```cpp
class SpreadsheetCell
{
    public:
    // Omitted for brevity
    SpreadsheetCell& operator+=(const SpreadsheetCell& rhs);
    SpreadsheetCell& operator-=(const SpreadsheetCell& rhs);
    SpreadsheetCell& operator*=(const SpreadsheetCell& rhs);
    SpreadsheetCell& operator/=(const SpreadsheetCell& rhs);
}; // Omitted for brevity
```

Code snippet from OperatorOverloading/SpreadsheetCell.h

Here are the implementations:

![](img/54b594caaf7430c479dc1b5dd490a4e6_234_1.png)

```cpp
SpreadsheetCell& SpreadsheetCell::operator+=(const SpreadsheetCell& rhs)
{
    set(mValue + rhs.mValue); // Call set to update mValue and mString.
    return *this;
}
```

```cpp
SpreadsheetCell& SpreadsheetCell::operator-=(const SpreadsheetCell& rhs)
{
    set(mValue -= rhs.mValue); // Call set to update mValue and mString.
    return *this;
}
```

```cpp
SpreadsheetCell& SpreadsheetCell::operator*=(const SpreadsheetCell& rhs)
{
    set(mValue *= rhs.mValue); // Call set to update mValue and mString.
    return *this;
}
```

```cpp
SpreadsheetCell& SpreadsheetCell::operator/=(const SpreadsheetCell& rhs)
{
    if (rhs.mValue == 0)
        throw invalid_argument("Divide by zero.");
    set(mValue /= rhs.mValue); // Call set to update mValue and mString.
    return *this;
}
```

Code snippet from OperatorOverloading/SpreadsheetCell.cpp

The shorthand arithmetic operators are combinations of the basic arithmetic and the assignment operators. With the above definitions, you can now write code like this:

![](img/54b594caaf7430c479dc1b5dd490a4e6_235_0.png)

```cpp
SpreadsheetCell myCell(4), aThirdCell(2);
aThirdCell += myCell;
aThirdCell += 5.4;
```

Code snippet from OperatorOverloading/SpreadsheetCellTest.cpp

You cannot, however, write code like this (which is a good thing):

```
5.4 += aThirdCell;
```

## Overloading Comparison Operators

The comparison operators, such as >, <, and ==, are another useful set of operators to define for your classes. Like the basic arithmetic operators, they should be global friend functions so that you can use implicit conversion on both the left-hand side and right-hand side of the operator. The comparison operators all return a bool. Of course, you can change the return type, but we don’t recommend it. Here are the declarations and definitions:

![](img/54b594caaf7430c479dc1b5dd490a4e6_235_1.png)

```cpp
class SpreadsheetCell
{
public:
    // Omitted for brevity
    // friend bool operator==(const SpreadsheetCell& lhs,
    //     const SpreadsheetCell& rhs);
    friend bool operator<(const SpreadsheetCell& lhs,
        const SpreadsheetCell& rhs);
    friend bool operator>(const SpreadsheetCell& lhs,
        const SpreadsheetCell& rhs);
    friend bool operator!=(const SpreadsheetCell& lhs,
```

