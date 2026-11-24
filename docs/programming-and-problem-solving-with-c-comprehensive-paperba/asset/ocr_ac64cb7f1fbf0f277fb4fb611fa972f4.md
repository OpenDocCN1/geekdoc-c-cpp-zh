# Problem-Solving Case Study

# WriteListToFile (in: ofstream)

```
Reset the list
Write list.GetLength()
WHILE list.HasNext()
    Set entry to next item
    Set time to entry.GetTime()
    Set name to entry.GetName()
    Set date to entry.GetDate()
    Write time.GetHours(), time.GetMinutes(), time.GetSeconds()
    Write date.GetMonth(), date.GetDay(), date.GetYear()
    Write name.GetFirstName(), name.GetMiddleName(), name.GetLastName()
```

Here is the implementation file for class AppointmentCalendar:

```
//********************************************************************
//  IMPLEMENTATION FILE for AppointmentCalendar
//********************************************************************
#include "AppointmentCalendar.h"
#include <string>
#include <fstream>
#include <iostream>
using namespace std;

AppointmentCalendar::AppointmentCalendar(ifstream& inFile)
{
   int hours, minutes, seconds;   // For class TimeOfDay
   int month, day, year;          // For class Date
   string first, middle, last;    // For class Name
   int numberEntries;

   inFile >> numberEntries; counter = numberEntries;
   for (int counter = 0; counter < numberEntries; counter++)
   {
      inFile >> hours >> minutes >> seconds;
      TimeOfDay time(hours, minutes, seconds);
      inFile >> month >> day >> year;
      Date date(month, day, year);
      inFile >> first >> middle >> last;
      Name name(first, middle, last);
      EntryWithDate entry(date, time, name);
      list.Insert(entry);
   }
}
//********************************************************************
```