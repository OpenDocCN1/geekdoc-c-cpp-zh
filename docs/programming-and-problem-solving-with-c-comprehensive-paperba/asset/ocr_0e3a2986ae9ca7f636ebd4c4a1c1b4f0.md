```
Name::Name( string firstName, string middleName, string lastName )
{
   first = firstName;
   last = lastName; // Assign parameters
   middle = middleName;
}
```

```
//****************************************************
string Name::GetFirstName() const
{
   return first; }
//****************************************************
string Name::GetLastName() const
{
   return last; }
//****************************************************
string Name::GetMiddleName() const
{
   return middle; }
//****************************************************
char Name::GetMiddleInitial() const
{
   return middle.at(0); }
//****************************************************
```

```
RelationType Name::ComparedTo(Name otherName ) const
{
   if ( last < otherName.last )
      return BEFORE;
   else if ( otherName.last < last )
      return AFTER;
   else if ( first < otherName.first )
      return BEFORE;
   else if ( otherName.first < first )
      return AFTER;
   else if ( middle < otherName.middle )
      return BEFORE;
   else if ( otherName.middle < middle )
      return AFTER;
   else
      return SAME;
}
```

Here is a driver program that creates two Name objects and manipulates them:

```
//****************************************************
// This program creates two name objects and manipulates them.
//****************************************************
#include <iostream>
#include <string>
#include "Name.h"
```