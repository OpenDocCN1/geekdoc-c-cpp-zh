After the DateTime constructor's parentheses is a colon, followed by calls to the Date constructor and the Time constructor. The calls are separated by a comma. When using multiple inheritance, the general format of a derived class's constructor header is,

```
DerivedClassName(ParameterList) : BaseClassName(ArgumentList),
BaseClassName(ArgumentList), ...]
```

Look at the function header for the second constructor, which appears in lines 22 and 23:

```
DateTime::DateTime(int dy, int mon, int yr, int hr, int mt, int sc) :
Date(dy, mon, yr), Time(hr, mt, sc)
```

This DateTime constructor accepts arguments for the day (dy), month (mon), year (yr), hour (hr), minute (mt), and second (sc). The dy, mon, and yr parameters are passed as arguments to the Date constructor. The hr, mt, and sc parameters are passed as arguments to the time constructor.

The order that the base class constructor calls appear in the list does not matter. They are always called in the order of inheritance. That is, they are always called in the order they are listed in the first line of the class declaration. Here is line 10 from the DateTime.h file:

```
class DateTime : public Date, public Time
```

Because Date is listed before Time in the DateTime class declaration, the Date constructor will always be called first. If the classes use destructors, they are always called in reverse order of inheritance. Program 15-17 shows these classes in use.

# Program 15-17

```
// This program demonstrates a class with multiple inheritance.
#include <iostream>
#include "DateTime.h"
using namespace std;

int main()
{
   // Define a DateTime object and use the default
   // constructor to initialize it.
   DateTime emptyDay;

   // Display the object's date and time.
   cout << emptyDay.getDateTime() << endl;

   // Define a DateTime object and initialize it
   // with the date 2/4/60 and the time 5:32:27.
   DateTime pastDay(2, 4, 60, 5, 32, 27);

   // Display the object's date and time.
   cout << pastDay.getDateTime() << endl;
   return 0;
}
```