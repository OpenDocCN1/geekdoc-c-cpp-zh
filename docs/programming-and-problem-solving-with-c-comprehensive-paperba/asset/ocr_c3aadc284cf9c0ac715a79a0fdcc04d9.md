# # 13.5 Sorted List of Classes

In Chapter 12, we created an Entry class in preparation for an appointment calendar. Now let's create a sorted list of Entry objects. Sorted—by what? Name or time? Because we are looking ahead toward creating an appointment calendar, let's keep the list sorted by time.

Can we use our SortedList class as is or must we make some changes? If the items on the list can be compared using the relational operators, then the only change necessary is the type of ItemType. If the items on the list are of a type that cannot be compared by the relational operators, the class must provide a comparison operator. Our Entry class does not have a comparison function, but our TimeOfDay class does: ComparedTo. We must enhance class Entry with a ComparedTo function, which merely calls the TimeOfDay ComparedTo function.

Which SortedList functions need to be changed because they compare objects? IsThere, Insert, and Delete compare two objects. First we add function ComparedTo to class Entry.

```
/*
// SPECIFICATION FILE (Entry.h)
// This file contains the specification of the Entry ADT, which has
// two contained classes, Name and Time.
// A ComparedTo function has been added to this class.
//**********************************************************************

#include "TimeOfDay.h"
#include "Name.h"
#include <stream>
#include <string>
#include "RelationType"

class Entry
{
public:
  string GetNameStr() const;
  // Post: Returns the first and last name of Name object
  //       with a blank in between
  string GetTimeStr() const;
  // Post: Returns the hours and minutes from TimeOfDay object
  //       with a colon in between

  Entry();
  // Default constructor
  // Post: Entry object has been constructed
  //       Name and TimeOfDay objects have been constructed using
  //       their default constructors
  Entry(string firstName, string middleName, string lastName,
        int initHours, int initMinutes, int initSeconds );
  // Parameterized constructor
```