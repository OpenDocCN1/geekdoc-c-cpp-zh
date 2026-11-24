# Problem-Solving Case Study

```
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
```

The algorithm for the ComparedTo function is a little complex. We are required to return an item of RelationType, but AppointmentCalendar is interested only in equality. If the name and the date are not equal, what do we send back: BEFORE or AFTER? In this case, let's use the comparison of the dates to determine the order.

```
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
```