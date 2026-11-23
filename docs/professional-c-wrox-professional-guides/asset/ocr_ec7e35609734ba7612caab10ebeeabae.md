```
Spreadsheet& Spreadsheet::operator=(const Spreadsheet& rhs)
{
    // Check for self-assignment.
    if (this == &rhs) {
        return *this;
    }

    // Free the old memory.
    for (int i = 0; i < mWidth; i++) {
        delete [] mCells[i];
    }
    delete [] mCells;

    mCells = nullptr;

    // Copy the new memory.
    copyFrom(rhs);

    return *this;
}
```

Code snippet from Spreadsheet\Spreadsheet.cpp

# Disallowing Assignment and Pass-By-Value

Sometimes when you dynamically allocate memory in your class, it’s easiest just to prevent anyone from copying or assigning to your objects. You can do this by marking your `operator=` and copy constructor private. That way, if anyone tries to pass the object by value, return it from a function or method, or assign to it, the compiler will complain. Here is a `Spreadsheet` class definition that prevents assignment and pass-by-value:

![](bbox=[0.05, 0.54, 0.1, 0.59])

```
class Spreadsheet
{
    // Code omitted for brevity
private:
    Spreadsheet(const Spreadsheet& src);
    Spreadsheet& operator=(const Spreadsheet& rhs);
};
```

Code snippet from SpreadsheetNoCopyAssignSpreadsheet.h

You don't need to provide implementations for `private` copy constructors and assignment operators. The linker will never look for them because the compiler won’t allow code to call them. When you write code to copy or assign to a `Spreadsheet` object, the compiler will complain with a message like:

> '=' : cannot access private member declared in class 'Spreadsheet'.

> Instead of making your `operator=` and copy constructor private, you can make them `protected` if you want to allow subclasses to use them. Subclasses are discussed in Chapter 8.