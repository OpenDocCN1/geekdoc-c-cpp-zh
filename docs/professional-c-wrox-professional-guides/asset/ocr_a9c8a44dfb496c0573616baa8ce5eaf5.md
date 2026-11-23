they exist on a per-object basis. Thus, when you want to call the method or access the member via the pointer, you must dereference the pointer in the context of an object. Here is an example:

```
SpreadsheetCell myCell(123);
double (SpreadsheetCell::*methodPtr)() const = &SpreadsheetCell::getValue;
cout << (myCell.*methodPtr)() << endl;

Code snippet from PtrsToMethodsAndMembers/SpreadsheetCellTest.cpp
```

Don't panic at the syntax. The second line declares a variable called methodPtr of type pointer to a non-static const method that takes no arguments and returns a double. At the same time, it initializes this variable to point to the getValue() method of the SpreadsheetCell class. This syntax is quite similar to declaring a simple function pointer, except for the addition of SpreadsheetCell:: before the *methodPtr. Note also that the & is required in this case.

The third line calls the getValue() method (via the methodPtr pointer) on the myCell object. Note the use of parentheses surrounding myCell.*methodPtr. They are needed because () has higher precedence than *.

Most of the time C++ programmers simplify the second line by using a typedef:

```
SpreadsheetCell myCell(123);
typedef double (SpreadsheetCell::*PtrToGet)() const;
PtrToGet methodPtr = &SpreadsheetCell::getValue;
cout << (myCell.*methodPtr)() << endl;

Code snippet from PtrsToMethodsAndMembers/SpreadsheetCellTest.cpp
```

Pointers to methods and members usually won't come up in your programs. However, it's important to keep in mind that you can't dereference a pointer to a non-static method or member without an object. Every so often, you'll find yourself wanting to try something like passing a pointer to a non-static method to a function such as qsort() that requires a function pointer, which simply won't work .

> Note that C++ permits you to dereference a pointer to a static member or method without an object.

# SMART POINTERS

Memory management in C++ is a perennial source of errors and bugs. Many of these bugs arise from the use of dynamic memory allocation and pointers. When you extensively use dynamic memory allocation in your program and pass many pointers between objects, it's difficult to remember to call delete on each pointer exactly once and at the right time. The consequences of getting it wrong are severe: When you free exactly once and at the right time. The consequences of getting it wrong are severe: When you free exactly once and at the right time.