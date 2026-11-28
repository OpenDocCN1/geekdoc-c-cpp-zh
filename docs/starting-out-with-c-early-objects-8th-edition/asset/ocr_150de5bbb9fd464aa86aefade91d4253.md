```
public:
    Person(string name, string month, int day, int year, Country *pc):
        dateOfBirth(month, day, year), name(name), pCountry(pc)
    {
    }
};
```

# Aggregation, Composition, and Object Lifetimes

Composition is a term used to describe special cases of aggregation in which the lifetime of the owned object coincides with the lifetime of its owner. A good example of composition is when a class C contains a member that is an object of another class D. The contained D object is created at the same time that the C object is created and is destroyed when the containing C object is destroyed or goes out of scope. Another example of composition is when a class C contains a pointer to a D object, and the D object is created by the C constructor and destroyed by the C destructor.

The following program features modified versions of the above classes designed to illustrate aggregation, composition, and object lifetimes. Each class has a constructor to announce the creation of its objects and a destructor to announce their demise. The Person class has a static member

```
int Person::uniquePersonID;
```

that is used to generate numbers assigned to Person objects as they are created. These numbers serve as a sort of universal personal identification number, much as social security numbers are used to identify people in the United States. The numbers are stored in a personID field of the Person and Date classes and are used to identify objects being created or destroyed. Each dateOfBirth object carries the same personID number as the Person object that contains it.

# Program 11-17

```
1 // This program illustrates aggregation, composition
2 // and object lifetimes.
3 #include <iostream>
4 #include <string>
5 using namespace std;
6
7 class Date
8 {
9     string month;
10    int day, year;
11    int personID; // ID of person whose birthday this is
12 public:
13    Date(string m, int d, int y, int id):
14       month(m), day(d), year(y), personID(id)
15    {
16       cout << "Date-Of-Birth object for person "
17          << personID << " has been created.\n";
18    }
19   ~Date()
```