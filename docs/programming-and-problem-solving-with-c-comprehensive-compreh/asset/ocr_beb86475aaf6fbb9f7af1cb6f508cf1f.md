```
bool AppointmentCalendar::IsThere(Name name, Date date)
{
    TimeOfDay time;
    EntryWithDate entry(date, time, name);
    return find(entryList.begin(), entryList.end(), entry)
           != entryList.end();
}
```

```
//************************************************************
EntryWithDate AppointmentCalendar::GetEntry(Name name, Date date)
{
    TimeOfDay time;
    EntryWithDate searchEntry(date, time, name);
    list<EntryWithDate>::iterator location =
        find(entryList.begin(), entryList.end(), searchEntry);
    EntryWithDate entry = *location;
    entryList.erase(location);
    return entry;
}
```

```
//************************************************************
void AppointmentCalendar::InsertEntry(EntryWithDate entry)
{ entryList.push_back(entry); }
```

```
//************************************************************
void AppointmentCalendar::WriteListToFile(ofstream& outFile)
{
    EntryWithDate entry;
    Name name;
    Date date;
    TimeOfDay time;
    outFile << entryList.size() << endl;
    list<EntryWithDate>::iterator location;
    for (location = entryList.begin();
         location != entryList.end(); location++)
    {
        entry = *location;
        time = entry.GetTime();
        outFile << time.GetHours() << ':' << time.GetMinutes() << ':'
                << time.GetSeconds() << ':' << ' ';
        date = entry.GetDate();
        outFile << date.GetMonth() << ':' << date.GetDay() << ':'
                << date.GetYear() << ':';
        name = entry.GetName();
        outFile << name.GetFirstName() << ':' << name.GetMiddleName()
                << ':' << name.GetLastName() << endl;
    }
    outFile.close();
}
```

TESTING: Here is the driver's output, using the same test data as before. The results match what
was output by the version in Chapter 15.
Here is the input file: