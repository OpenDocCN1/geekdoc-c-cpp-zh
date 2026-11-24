# SOFTWARE MAINTENANCE CASE STUDY: Appointment Calendar Using STL List

```
outFile << name.GetFirstName() << ' ' << name.GetMiddleName()
          << ' ' << name.GetLastName() << endl;
}
outFile.close();
}
```

As before, we have to account for the change in the paradigm of how we create and manage iterators in the STL versus our List ADT. However, we already know how to traverse a list from beginning to end: We simply use a For loop along with calls to begin and end. We also need to declare an iterator of the appropriate type, which we call location. Because location is a pointer to an entry, we must dereference it and assign the result to entry, instead of assigning the result of GetNextItem. Finally, our use of the GetLength method becomes a call to size.

Here, then, is the complete implementation for AppointmentCalendar, with all of the changes highlighted.

```
// *******************************************************
// IMPLEMENTATION FILE for AppointmentCalendar
// *******************************************************
#include <string>
#include <fstream>
#include <list>
#include <algorithm>
#include "AppointmentCalendar.h"
using namespace std;
AppointmentCalendar::AppointmentCalendar(ifstream& inFile)
{
    int hours, minutes, seconds; // for class TimeOfDay
    int month, day, year; // for class Date
    string first, middle, last; // for class Name
    int numberEntries;
    for (int counter = 0; counter < numberEntries; counter++)
    {
        ifile >> hours >> minutes >> seconds;
        TimeOfDay time(hours, minutes, seconds);
        ifile >> month >> day >> year;
        Date date(month, day, year);
        ifile >> first >> middle >> last;
        Name name(first, middle, last);
        EntryWithDate entry(date, time, name);
        entryList.push_back(entry);
    }
}
// *******************************************************
```