```
// ********************************************************
// SPECIFICATION File for a Date ADT
// ********************************************************

#include "RelationType.h"
class Date
{
public:
    Date();
    Date(int initMonth, int initDay, int initYear);
    // Knowledge responsibilities
    int GetMonth() const;
    int GetDay() const;
    int GetYear() const;

    // RelationType COMPAREDTo(Date otherDate) const;
    // Post: Returns BEFORE if instance comes before otherEntry;
    //       Returns SAME if instance and otherEntry are the same;
    //       Returns AFTER if instance comes after otherEntry

private:
    int month;
    int day;
    int year;
};
```

And here is the implementation file:

```
// ********************************************************
// IMPLEMENTATION File for a Date ADT
// Month, day, and year are kept as integers
// ********************************************************

#include <iostream>
#include "Date.h"
#include "RelationType.h"
using namespace std;

Date::Date()
{
    month = 1;
    day = 1;
    year = 1582;
}
// ********************************************************
```