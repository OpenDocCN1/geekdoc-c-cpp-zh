# Problem-Solving Case Study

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
WHILE entry.comparedTo(otherEntry) != SAME
    Set entry to list.GetNextItem()
Delete entry from list
Return entry
```

What happens if there is no entry that matches the given date and time? In Chapter 16 we introduce a construct to handle such a case: exceptions and the try-catch statement. For the moment, we make it a precondition that such an entry exists. We then add an IsThere function to class AppointmentCalendar, thereby giving the client a tool to guarantee the precondition.

InsertEntry just calls the Insert operation for the list. The WriteListToFile operation is the inverse of the constructor.