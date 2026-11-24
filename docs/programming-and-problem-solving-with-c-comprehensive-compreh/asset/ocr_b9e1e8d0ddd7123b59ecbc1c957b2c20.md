```
// *******************************************************
// SPECIFICATION FILE for class AppointmentCalendar
// *******************************************************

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
    // Returns entry with time field equal to time
    // Pre: entry with time field equal to time exists

    // Action responsibilities
    void InsertEntry(EntryWithDate inEntry);
    // Inserts entry into list
    void WriteListToFile(ofstream& outFile);
    // Writes list to outFile

private:
    List list;
};
```

Constructor: The constructor should read in the entries and insert them in the list. Because AppointmentCalendar will also write out the revised file, we must determine what the file looks like as well. There are three classes, each with three data values. Date's and TimeOfDay's data are integer values, while Name's data consists of strings. Let's write the integer values first followed by the strings. Which kind of loop shall we use to input the data? Because we always update the file after each session, let's have WriteListToFile put the number of entries as the first value on the file. This value can be used in a count-controlled loop to read in the entries.

# AppoptmentCalendar (In: ifstream)

+   Read number of entries
+   FOR counter going from 0 to numberEntries - 1
+   Read hours, minutes, seconds
+   Read month, day, year
+   Read first, middle, last
+   TimeOfDay time(hours, minutes, seconds)
+   Date date(month, day, year)
+   Name name(first, middle, last)
+   EntryWithDate entry(date, time, name)