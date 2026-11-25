```
bool leapyear(int y); // true if y is a leap year

bool operator==(const Date& a, const Date& b);
bool operator!=(const Date& a, const Date& b);

ostream& operator<<(ostream& os, const Date& d);
istream& operator>>(istream& is, Date& dd);

Day day_of_week(const Date& d); // day of week of d
Date next_Sunday(const Date d); // next Sunday after d
Date next_weekday(const Date& d); // next weekday after d
} // Chrono
```

The definitions go into file Chrono.cpp:

```
// Chrono.cpp

#include "Chrono.h"

namespace Chrono {
// member function definitions:

Date::Date(int yy, Month mm, int dd)
    : y(yy), m(mm), d(dd)
{
    if (!is_date(yy,mm,dd)) throw Invalid();
}

const Date& default_date()
{
    static Date dd(2001,Month::jan,1); // start of 21st century
    return dd;
}

Date::Date()
    :y(default_date().year()),
    m(default_date().month()),
    d(default_date().day())
{
}

void Date:: add_day(int n)
{
    // ...
:
```