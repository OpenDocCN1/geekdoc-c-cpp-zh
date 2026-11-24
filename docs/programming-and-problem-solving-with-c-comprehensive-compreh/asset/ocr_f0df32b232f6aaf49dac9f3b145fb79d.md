```
cout << " Date " << entry.GetDate().GetMonth() << '/'
<< entry.GetDate().GetDay() << " '/"
<< entry.GetDate().GetYear() << endl;
cout << " Name " << entry.GetName().GetFirstName() << ' '
<< entry.GetName().GetLastName() << endl << endl;
InputCode = GetInputCode();
switch (inputCode)
{
 case 'T' : time = GetTime(); break;
 case 'D' : date = GetDate(); break;
 case 'N' : name = GetName(); break;
}
EntryWithDate entry(date, time, name);
calendar.InsertEntry(entry);
}
else
cout << " No entry exists with this name and date" << endl;
cout << " Do you wish to continue changing entries? 'Y' or 'N'"
<< endl;
cin >> yesOrNo;
if (toupper(yesOrNo) == 'Y')
{
 GetEntryToChange(name, date);
 while ((toupper(yesOrNo == 'Y')));
 infile.close();
 ofstream outfile;
 outfile.open("CalendarFile");
 calendar.WriteListToFile(outfile);
 file.close();
return 0;
}
```

```
char GetInputCode()
{
 char inputCode;
 cout << " Enter field to change: 'T' (time) 'D' (date) 'N' (name)"
 << endl;
 cin >> inputCode;
 return toupper(inputCode);
}
```

```
TimeOfDay GetTime()
{
 int hours, minutes, seconds;
 cout << " Enter time as hours, minutes, seconds " << endl;
 cin >> hours >> minutes >> seconds;
 TimeOfDay time(hours, minutes, seconds);
 return time;
}
```