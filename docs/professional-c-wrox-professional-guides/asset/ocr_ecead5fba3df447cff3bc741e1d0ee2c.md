```
SpreadsheetCell();
SpreadsheetCell(double initialValue);
// Omitted for brevity
protected:
    double mValue;
    string mString;
    mutable int mNumAccesses;
});
Spreadsheet::SpreadsheetApplication& theApp,
    int inWidth = kMaxWidth, int inHeight = kMaxHeight);
Spreadsheet::Spreadsheet& src);
~Spreadsheet();
// Remainder of Spreadsheet declarations omitted for brevity
};
```

Now, the SpreadsheetCell class is defined inside the Spreadsheet class, so anywhere you refer to a SpreadsheetCell outside of the Spreadsheet class you must qualify the name with the Spreadsheet:: scope. This applies even to the method definitions. For example, the default constructor now looks like this:

```
Spreadsheet::SpreadsheetCell::SpreadsheetCell() : mValue(0), mNumAccesses(0) {
}
```

This syntax can quickly become clumsy. For example, the definition of the SpreadsheetCell assignment operator now looks like this:

```
Spreadsheet::SpreadsheetCell& Spreadsheet::SpreadsheetCell::operator=(
    const SpreadsheetCell& rhs)
{
    if (this == &rhs) {
        return *this;
    }
    mValue = rhs.mValue;
    mString = rhs.mString;
    mNumAccesses = rhs.mNumAccesses;
    return *this;
}
```

In fact, you must even use the syntax for return types (but not parameters) of methods in the Spreadsheet class itself:

```
Spreadsheet::SpreadsheetCell Spreadsheet::getCellAt(int x, int y)
{
    if (!inRange(x, mWidth) || !inRange(y, mHeight)) {
        throw std::out_of_range("");
```