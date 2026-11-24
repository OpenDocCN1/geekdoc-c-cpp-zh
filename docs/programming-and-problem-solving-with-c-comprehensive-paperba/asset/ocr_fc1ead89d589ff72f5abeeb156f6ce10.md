```
```cpp
Date GetDate()
{
    int month, day, year;
    cout << "Enter date as month, day, and year " << endl;
    cin >> month >> day >> year;
    Date date(month, day, year);
    return date;
}
```
```

```
```cpp
Name GetName()
{
    string first, middle, last;
    cout << "Enter name as first, middle, last" << endl;
    cin >> first >> middle >> last;
    Name name(first, middle, last);
    return name;
}
```
```

```
```cpp
void GetEntryToChange(Name& name, Date& date)
{
    cout << "Enter name of entry to change:"
         << endl;
    name = GetName();
    cout << "Enter date of entry to change"
         << endl;
    date = GetDate();
}
```
```

Here is the input file, followed by a scenario of three changes:

# CalendarFile

```
5
8 20 0 10 12 2009 Boris Becker Brown
8 45 0 10 11 2009 Sara Jane Jones
12 30 0 10 11 2009 Susy Smiley Baker
8 30 0 10 12 2009 Bill Bradley Britton
9 30 0 11 5 2010 Mary Jane Smith
```