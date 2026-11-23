> NOTE Non-static data members can also be declared const. For example, the mid data member could be declared as const. Because you cannot assign to const data members, you need to initialize them with in-class initializers or with ctor-initializers. Depending on your use case, this might mean that an assignment operator cannot be provided for your class with non-static const data members. If that’s the case, the assignment operator is typically marked as deleted.

kMaxHeight and kMaxWidth are public, so you can access them from anywhere in your program as if they were global variables, but with slightly different syntax. You must specify that the variable is part of the Spreadsheet class with the :: scope resolution operator:

```
cout << "Maximum height is: " << Spreadsheet::kMaxHeight << endl;
```

These constants can also be used as default values for the constructor parameters. Remember that you can only give default values for a continuous set of parameters starting with the rightmost parameter:

```
class Spreadsheet
{
public:
    Spreadsheet(size_t width = kMaxWidth, size_t height = kMaxHeight);
    // Omitted for brevity
};
```

# Reference Data Members

Spreadsheets and SpreadsheetCells are great, but they don’t make a very useful application by themselves. You need code to control the entire spreadsheet program, which you could package into a SpreadsheetApplication class.

The implementation of this class is unimportant at the moment. For now, consider this architecture problem: how can spreadsheets communicate with the application? The application stores a list of spreadsheets, so it can communicate with the spreadsheets. Similarly, each spreadsheet could store a reference to the application object. The Spreadsheet class must then know about the SpreadsheetApplication class, and the SpreadsheetApplication class must know about the Spreadsheet class. This is a circular reference and cannot be solved with normal #includes. The solution is to use a forward declaration in one of the header files. The following is a new Spreadsheet class definition that uses a forward declaration to tell the compiler about the SpreadsheetApplication class. Chapter 11 explains another benefit of forward declarations: they can improve compilation and linking times.

```
class SpreadsheetApplication; // forward declaration
class Spreadsheet
{
public:
    Spreadsheet(size_t width, size_t height,
                SpreadsheetApplication& theApp);
```