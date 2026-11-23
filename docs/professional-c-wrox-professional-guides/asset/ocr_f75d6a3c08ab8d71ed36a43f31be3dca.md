Now all the methods of the Spreadsheet class can access the private and protected data members and methods of the SpreadsheetCell class.

If you only want to make a specific member function of the Spreadsheet class a friend, you can do that as follows:

![](bbox=[0.04, 0.21, 0.08, 0.25])

```
class SpreadsheetCell
{
public:
    friend void Spreadsheet::setCellAt(int x, int y,
                                       const SpreadsheetCell& cell);
    // Remainder of the class omitted for brevity
};
```

Code snippet from Friends/FriendMethod/SpreadsheetCell.h

Note that a class needs to know which other classes, methods, or functions wish to be its friends; a class, method or function cannot declare itself to be a friend of some other class and access the non-public names of that class.

You might, for example, want to write a function to verify that the string of a SpreadsheetCell object is not empty. You might want this verification routine to be outside the SpreadsheetCell class to model an external audit, but the function should be able to access the internal data members of the object in order to check it properly. Here is the SpreadsheetCell class definition with a friend checkSpreadsheetCell() function:

![](bbox=[0.04, 0.53, 0.08, 0.57])

```
class SpreadsheetCell
{
public:
    friend bool checkSpreadsheetCell(const SpreadsheetCell& cell);
};
// Omitted for brevity
```

Code snippet from Friends/SpreadsheetCell.h

The friend declaration in the class serves as the function's prototype elsewhere (although it's harmless to do so). There's no need to write the

Here is the function definition:

![](bbox=[0.04, 0.75, 0.08, 0.79])

```
bool checkSpreadsheetCell(const SpreadsheetCell& cell)
{
    return !(cell.mString.empty());
}
```

Code snippet from Friends/SpreadsheetCell.cpp

You write this function just like any other function, except that you can directly access private and protected data members of the SpreadsheetCell class. You don't repeat the friend keyword on the function definition.