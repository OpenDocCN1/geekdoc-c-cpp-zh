iterators to be kept externally and to supply algorithms that traverse the data. We must now adapt this method to that alternate paradigm.

We already know that we can use find to replace the search operation. Obviously, that means we can delete the entire loping structure. But what do we do with the result from find? It returns a pointer to the entry, rather than the entry itself. We should declare an iterator of the appropriate type, assign the find result to it, and then dereference it before passing the entry back. At least the Delete operation has an equivalent form in list: We just call erase.

As we start coding, one other stylistic change comes to light. We named otherEntry because of how it would be used in the ComparedTo function. Given that it is the target of the find function, that name now seems inappropriate. Let's call it searchEntry instead.

Here is the revised code for GetEntry, with the changes highlighted.

![](bbox=[0.15, 0.295, 0.85, 0.46])

The change to the original InsertEntry method is trivial. We just replace the call to Insert with a call to push_back. Lastly, we review the WriteListToFile method.

```
void AppointmentCalendar::WriteListToFile(ofstream& outFile)
{
    EntryWithDate entry;
    Name name;
    Date date;
    TimeOfDay time;
    list.ResetList();
    outFile << list.GetLength() << endl;
    while (list.HasNext())
    {
        entry = list.GetNextItem();
        time = entry.GetTime();
        outFile << time.GetHours() << ':' << time.GetMinutes() << ':'
                << time.GetSeconds() << ':';
        date = entry.GetDate();
        outFile << date.GetMonth() << '/' << date.GetDay() << '/'
                << date.GetYear() << ':' ;
        name = entry.GetName();
        outFile << name.GetFirstName() << ' ' << name.GetMiddleName()
                << ' ' << name.GetLastName() << endl;
    }
    outFile.close();
}
```