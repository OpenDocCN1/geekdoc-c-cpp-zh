data members from the source object directly to the destination object. That presents problems when you dynamically allocate memory in your object. For example, the following code copies the spreadsheet s1 to initialize s when s1 is passed to the printSpreadsheet() function:

```
#include "Spreadsheet.h"

void printSpreadsheet(Spreadsheet s)
{
    // Code omitted for brevity.
}

int main()
{
    Spreadsheet s1(4, 3);
    printSpreadsheet(s1);
    return 0;
}
```

The Spreadsheet contains one pointer variable: mCells. A shallow copy of a spreadsheet gives the destination object a copy of the mCells pointer, but not a copy of the underlying data. Thus, you end up with a situation where both s and s1 have a pointer to the same data, as shown in Figure 9-2.

![](bbox=[0.14, 0.46, 0.6, 0.72])

# FIGURE 9-2

If s changes something to which mCells points, that change shows up in s1 too. Even worse, when the printSpreadsheet() function exits, s's destructor is called, which frees the memory pointed to by mCells. That leaves the situation shown in Figure 9-3.