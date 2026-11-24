```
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
```

Only the very last statement makes reference to **list**. Our class used **Insert** rather than **push_back** to add elements to the end of the list. We change this one line to the following and then move on to the next method: **entryList.push_back(entry);**

The **IsThere** method checks whether an entry is in the calendar merely by constructing an entry from its parameters and calling **IsThere** for the list. Now we have a problem: The STL **list** template doesn't provide an operation equivalent to a search. But wait! There are more than 60 algorithms in the other portion of the STL. Maybe we can find something there that will help us. Searching through our STL reference, we discover an algorithm called **find** that sounds promising.

The documentation for **find** says that it searches a container, starting from a beginning **iterator** up to an ending **iterator**, looking for a specified element. If it finds the element, it returns an **iterator** pointing to it (when there are multiple copies, **find** stops with the first one). If the element isn't found, the iterator points to the same place that the **end** method returns. Because we want to search the entire list, we can use **begin** and **end** to get the range iterators. To convert the result of the search into a **bool** indicating whether the entry is there, we just compare it with **end**. All we have to do is insert **#include <algorithm>** at the top of the file and change the return statement to the following:

```
return find(entryList.begin(), entryList.end(), entry)
   != entryList.end();
```

Next comes the workhorse method of this class, **GetEntry**, which searches for an entry to update and deletes it from the list.

```
EntryWithDate AppointmentCalendar::GetEntry(Name name, Date date)
{
    TimeOfDay time;
    EntryWithDate otherEntry(date, time, name);
    EntryWithDate entry;
    list.ResetList();
    entry = list.GetNextItem();
    while (entry.ComparedTo(otherEntry) != SAME)
    {
        entry = list.GetNextItem();
        list.Delete(entry);
    }
    return entry;
}
```

Our **List** class kept an iterator internally and allowed us to indirectly manage it by providing methods called **GetNextItem** and **ResetList**. The client code was responsible for looping through the list using these operations. The paradigm for the STL containers is to allow any number of