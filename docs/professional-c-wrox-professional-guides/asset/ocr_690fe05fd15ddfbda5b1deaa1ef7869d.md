```
int main()
{
    Spreadsheet s1(4, 3);
    printSpreadsheet(s1);
    return 0;
}

Code snippet from Spreadsheet/SpreadsheetTest.cpp
```

The Spreadsheet contains one pointer variable: mCells. A shallow copy of a spreadsheet gives the destination object a copy of the mCells pointer, but not a copy of the underlying data. Thus, you end up with a situation where both s and s1 have a pointer to the same data, as shown in Figure 7-2.

![](bbox=[0.145, 0.365, 0.815, 0.855])

FIGURE 7-2