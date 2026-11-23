or

```
SpreadsheetCell& operator=(const SpreadsheetCell& rhs) = delete;
```

# # Compiler-Generated Copy Constructor and Copy Assignment Operator

C++11 deprecated the generation of a copy constructor if the class has a user-declared copy assignment operator or destructor. If you still need a compiler-generated copy constructor in such a case, you can explicitly default one:

```
MyClass(const MyClass& src) = default;
```

C++11 also deprecated the generation of a copy assignment operator if the class has a user-declared copy constructor or destructor. If you still need a compiler-generated copy assignment operator in such a case, you can explicitly default one:

```
MyClass& operator=(const MyClass& rhs) = default;
```

# # Distinguishing Copying from Assignment

It is sometimes difficult to tell when objects are initialized with a copy constructor rather than assigned to with the assignment operator. Essentially, things that look like a declaration are going to be using copy constructors, and things that look like assignment statements are handled by the assignment operator. Consider the following code:

```
SpreadsheetCell myCell { 5 };
SpreadsheetCell anotherCell { myCell };
```

AnotherCell is constructed with the copy constructor. Now consider the following:

```
SpreadsheetCell aThirdCell = myCell;
```

aThirdCell is also constructed with the copy constructor, because this is a declaration. The operator= is not called for this line! This syntax is just another way to write SpreadsheetCell aThirdCell(myCell);. However, consider the following code:

```
anotherCell = myCell; // Calls operator= for anotherCell
```

Here, anotherCell has already been constructed, so the compiler calls operator=.

# # Objects as Return Values

When you return objects from functions, it is sometimes difficult to see exactly what copying and assigning is happening. For example, the implementation of SpreadsheetCell::getString() looks like this:

```
string SpreadsheetCell::getString() const
{
    return doubleToString(m_value);
}
```

Now consider the following code:

```
SpreadsheetCell myCell2 { 5 };
string s1;
s1 = myCell2.getString();
```