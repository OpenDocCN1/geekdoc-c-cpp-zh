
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

    // RelationType ComparedTo(Date otherDate) const;
    // Post: Returns BEFORE if instance comes before otherEntry;
    //       Returns SAME if instance and otherEntry are the same;
    //       Returns AFTER if instance comes after otherEntry

private:
    int month;
    int day;
    int year;
};

And here is the implementation file:

```cpp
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

Date::Date(int initMonth, int initDay, int initYear)
{
    month = initMonth;
    day = initDay;
    year = initYear;
}
//////////////////////////////////////////////////////////////
int Date::GetMonth() const
{ return month; }
//////////////////////////////////////////////////////////////
int Date::GetDay() const
{ return day; }
//////////////////////////////////////////////////////////////
int Date::GetYear() const
{ return year; }
//////////////////////////////////////////////////////////////
RelationType Date::ComparedTo(Date otherDate) const
{
    if (year < otherDate.year)
        return BEFORE;
    else if (year > otherDate.year)
        return AFTER;
    else if (month < otherDate.month)
        return BEFORE;
    else if (month > otherDate.month)
        return AFTER;
    else if (day < otherDate.day)
        return BEFORE;
    else if (day > otherDate.day)
        return AFTER;
    else return SAME;
}
```

## Problem-Solving Case Study

## EntryWithDate Class

The CRC card can be translated directly into the specification file for this class.

## Problem-Solving Case Study

```cpp
//-----------------------------------------------
// SPECIFICATION FILE for class EntryWithDate
// This class inherits from Entry
//-----------------------------------------------
#include "Date.h"
class EntryWithDate : public Entry
{
public:
   // Constructors
   EntryWithDate( );
   EntryWithDate(Date initDate, TimeOfDay initTime, Name initName);
   // Knowledge responsibility:
   Date GetDate( );
   // RelationType ComparedTo(EntryWithDate otherEntry) const:
   // Post: Returns BEFORE if instance comes before otherEntry;
   //       Returns SAME if instance and otherEntry are the same;
   //       Returns AFTER if instance comes after otherEntry
private:
   Date date;
};
```

The algorithm for the ComparedTo function is a little complex. We are required to return an item of RelationType, but AppointmentCalendar is interested only in equality. If the name and the date are not equal, what do we send back: BEFORE or AFTER? In this case, let's use the comparison of the dates to determine the order.

```cpp
//-----------------------------------------------
// IMPLEMENTATION FILE for class EntryWithDate
//-----------------------------------------------
#include "EntryWithDate.h"
EntryWithDate::EntryWithDate( )
{
}
//-----------------------------------------------
EntryWithDate::EntryWithDate(Date initDate,
                             TimeOfDay initTime, Name initName) :
   Entry(initName.GetFirstName(), initName.GetMiddleName(),
         initName.GetLastName( ), initTime.GetHours( ),
         initTime.GetMinutes(), initTime.GetSeconds())
{
   date = initDate;
}
//-----------------------------------------------
```

## Problem-Solving Case Study

Date EntryWithDate::GetDate()
{ return date; }
//********************************************************************
RelationType EntryWithDate::ComparedTo(EntryWithDate otherDate) const
{
   if (GetDate().ComparedTo(otherDate.GetDate()) == SAME
       && GetName().ComparedTo(otherDate.GetName()) == SAME)
      return SAME;
   else if (GetDate().ComparedTo(otherDate.GetDate()) == BEFORE)
      return BEFORE;
   else return AFTER;
}

## AppointmentCalendar Class

Which type of list should we use: sorted or unordered? It really doesn’t matter in this case. All we plan to do is insert, search, and delete entries. Let’s use an ordered array-based list. We must, however, change the comparison operations to use the ComparedTo function rather than the relational operators. This information, along with the CRC card, gives us enough information to write the specification file.

```cpp
//********************************************************************
// SPECIFICATION FILE for class AppointmentCalendar
//********************************************************************
#include "List.h"
#include <fstream>
using namespace std;

class AppointmentCalendar
{
public:
   // Constructor
   AppointmentCalendar(ifstream& inFile);
   // Knowledge responsibility
   EntryWithDate GetEntry(Name name, Date date);
   // Retrieves entry with time field equal to time
   // Pre: entry with time field equal to time exists

   // Action responsibilities
   void InsertEntry(EntryWithDate initEntry);
   // Inserts entry into list
   void WriteListToFile(ofstream& outFile);
   // Writes list to outFile

private:
   List list;
};
```

## Problem-Solving Case Study

Constructor: The constructor should read in the entries and insert them in the list. Because AppointmentCalendar will also write out the revised file, we must determine what the file looks like as well. There are three classes, each with three data values. Date's and TimeOfDay's data are integer values, while Name's data consists of strings. Let's write the integer values first followed by the strings. Which kind of loop shall we use to input the data? Because we always update the file after each session, let's have WriteListToFile put the number of entries as the first value on the file. This value can be used in a count-controlled loop to read in the entries.

```
AppointmentCalendar(in: filestream)
Read number of entries
FOR counter going from 0 to numberEntries - 1
    Read hours, minutes, seconds
    Read month, day, year
    Read first, middle, last
    TimeOfDay time(hours, minutes, seconds)
    Date date(month, day, year)
    Name name(first, middle, last)
    EntryWithDate entry(date, time, name)
```

Action Responsibilities: GetEntry takes a name and a date. The comparison operation used in the list compares only the name and date, but the object being compared must be an EntryWithDate. Thus, before we set up the iteration through the list, we must create a time object and then an EntryWithDate object using the time, name, and date.

```
GetEntry(in: name, date)
Function return value: EntryWithDate
TimeOfDay time:
EntryWithDate otherEntry(date, time, name)
Reset list
Set entry to list.GetNextItem()
WHILE entry.ComparedTo(otherEntry) != SAME
    Set entry to list.GetNextItem()
Delete entry from list
Return entry
```

What happens if there is no entry that matches the given date and time? In Chapter 16 we introduce a construct to handle such a case: exceptions and the try-catch statement. For the moment, we make it a precondition that such an entry exists. We then add an IsThere function to class AppointmentCalendar, thereby giving the client a tool to guarantee the precondition. InsertEntry just calls the Insert operation for the list. The WriteListToFile operation is the inverse of the constructor.

## Problem-Solving Case Study

### WriteListToFile (in: ofstream)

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

```cpp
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

   inFile >> numberEntries;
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
