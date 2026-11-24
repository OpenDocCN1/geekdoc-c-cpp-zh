
```cpp
cout << " Date " << entry.GetDate().GetMonth() << '/'
     << entry.GetDate().GetDay() << '/'
     << entry.GetDate().GetYear() << endl;
cout << " Name " << entry.GetName().GetFirstName() << ' '
     << entry.GetName().GetLastName() << endl << endl;
InputCode = GetInputCode();
switch (InputCode)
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
 while (toupper(yesOrNo) == 'Y');
 infile.close();
 ofstream outfile;
 outfile.open("CalendarFile");
 calendar.WriteListToFile(outfile);
 outfile.close();
return 0;
}
```

```cpp
char GetInputCode()
{
 char inputCode;
 cout << " Enter field to change: 'T' (time) 'D' (date) 'N' (name)"
     << endl;
 cin >> inputCode;
 return toupper(inputCode);
}
```

```cpp
TimeOfDay GetTime()
{
 int hours, minutes, seconds;
 cout << " Enter time as hours, minutes, seconds " << endl;
 cin >> hours >> minutes >> seconds;
 TimeOfDay time(hours, minutes, seconds);
 return time;
}
```

```cpp
//********************************************************************
Date GetDate()
{
    int month, day, year;
    cout << "Enter date as month, day, and year " << endl;
    cin >> month >> day >> year;
    Date date(month, day,year);
    return date;
}
//********************************************************************
Name GetName()
{
    string first, middle, last;
    cout << "Enter name as first, middle, last" << endl;
    cin >> first >> middle >> last;
    Name name(first, middle, last);
    return name;
}
//********************************************************************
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

Here is the input file, followed by a scenario of three changes:

## CalendarFile

![](img/bd41361c8cd4e736eeb035c1237fbe0f_1088_0.png)

Script from interactive session (client input is shaded):

```
Enter name of entry to change:
Enter name as first, middle, last
Mary Jane Smith
Enter date of entry to change
Enter date as month, day, and year
11 5 2010
Entry retrieved:
Time 9:30
Date 11/5/2010
Name Mary Jane Smith
Enter field to change: 'T' (time) 'D' (date) 'N' (name)
D
Enter date as month, day, and year
11 5 2009
Do you wish to continue changing entries? 'Y' or 'N'
y
Enter name of entry to change:
Enter name as first, middle, last
Bill Bradley Britton
Enter date of entry to change
Enter date as month, day, and year
10 12 2009
Entry retrieved:
Time 8:30
Date 10/12/2009
Name Bill Bradley Britton
Enter field to change: 'T' (time) 'D' (date) 'N' (name)
T
Enter time as hours, minutes, seconds
9 30 0
Do you wish to continue changing entries? 'Y' or 'N'
y
Enter name of entry to change:
Enter name as first, middle, last
Sara Jane Jones
Enter date of entry to change
Enter date as month, day, and year
10 11 2009
Entry retrieved:
Time 8:45
Date 10/11/2009
Name Sara Jones
```

![](img/bd41361c8cd4e736eeb035c1237fbe0f_1090_0.png)

## Testing and Debugging

Testing and debugging an object-oriented program is largely a process of testing and debugging the C++ classes on which the program is built. The top-level driver also needs testing, but this testing is usually uncomplicated—OOD tends to result in a simple driver.

To review how to test a C++ class, refer back to the “Testing and Debugging” section of Chapter 9. There we walked through the process of testing each member function of a class. We made the observation then that you could write a separate test driver for each member function or you could write just one test driver that tests all of the member functions. The latter approach is recommended only for classes that have a few simple member functions.

When an object-oriented program uses inheritance and composition, the order in which you test the classes is, in a sense, predetermined. If class X is derived from class Y, you cannot test X until you have designed and implemented Y. Thus it makes sense to test and debug class Y (the base class) before you test class X.

When class Y contains an object of class Z, then you should generally test Z before Y. If you’re waiting for someone else to finish the implementation of Z, however, you can still perform some initial tests on Y by writing a stub class for Z. A stub class provides a minimal implementation of the interface that allows a client class to operate. For example, if we were adding a function to determine the difference between two dates, we could code a stub that always returns BEFORE. That's sufficient to enable the client code to make the call and receive a value.

Stub classes also allow you to control the testing of a class more precisely, because you can write the stubs for the functions to return specific values. Why would that approach be helpful? When your class uses an object of a very complex class, it can be challenging to force the other class to return the values you need for testing. With a stub class, you have total—and very direct—control over what is returned to the class you are testing.

## Testing and Debugging Hints

- 1. Review the Testing and Debugging Hints in Chapter 12. They apply to the design and testing of C++ classes, which are at the heart of OOP.

- 2. When using inheritance, don't forget to include the word public when declaring the derived class:

```
class DerivedClass : public BaseClass
{
.
.
.
};
```

The word public makes BaseClass a public base class of DerivedClass. As a consequence, clients of DerivedClass can apply any public BaseClass operation (except constructors) to a DerivedClass object.

- 3. The header file containing the declaration of a derived class must #include the header file containing the declaration of the base class.

- 4. Although a derived class inherits the private and public members of its base class, it cannot directly access the inherited private members.

- 5. If a base class has a constructor, it is invoked before the body of the derived class's constructor is executed. If the base class constructor requires arguments, you must pass these arguments using a constructor initializer:

```
DerivedClass::DerivedClass( ... )
    : BaseClass(arg1, arg2)
{
.
.
.
}
```

If you do not include a constructor initializer, the base class's default constructor is invoked.

- 6. If a class has a member that is an object of another class and this member object's constructor requires arguments, you must pass these arguments using a constructor initializer:

```
SomeClass::SomeClass( ... )
    : memberObject(arg1, arg2)
{
    .
    .
    .
}
```

If there is no constructor initializer, the member object's default constructor is invoked.

- 7. To achieve dynamic binding of an operation to an object when passing class objects as arguments, you must
  - Pass the object by reference, not by value.
  - Declare the operation to be **virtual** in the base class declaration.

- 8. If a base class declares a virtual function, it must implement that function even if the body is empty.

- 9. A derived class cannot redefine the function return type of a virtual function.

## Summary

Object-oriented design (OOD) decomposes a problem into objects—self-contained entities in which data and operations are bound together. In OOD, data is treated as an active, rather than passive, quantity. Each object is responsible for one part of the solution, and the objects communicate by invoking one another's operations.

The OOD process begins by identifying potential objects and their operations. Brainstorming is used to produce a list of possible classes in the problem. Filtering reexamines the classes, looking for duplicate classes, unnecessary classes, and missing classes. CRC cards are then written for the classes that survive the filtering phase. Next, scenarios are examined to determine the responsibilities of the classes. Finally, algorithms are written to carry out the responsibilities and concrete data representations are chosen.

Object-oriented programming (OOP) is the process of implementing an object-oriented design by using language mechanisms for data abstraction, inheritance, and dynamic binding (polymorphism). Inheritance allows any
