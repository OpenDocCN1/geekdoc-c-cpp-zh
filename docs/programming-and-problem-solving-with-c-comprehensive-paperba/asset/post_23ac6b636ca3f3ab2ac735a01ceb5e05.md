
There are two ways to change this database record. One would be to call a method that directly changes the value in the baby's name field. For example, we could write the function as follows:

```
void SetBabyName( Name newName )
{
    babyName = newName;
}
```

Given an instance of the BirthRecord class called newBaby, we can call this method with the following statement:

```
newBaby.SetBabyName( someName ); // Changes the baby name field
```

Such a method is called a transformer or a mutator. A transformer is an example of an action responsibility. Having a transformer makes BirthRecord a mutable class. Note that there is no special C++ syntax to denote that SetBabyName is a transformer. Instead, a method is a transformer simply by virtue of what it does: It changes the information stored in an existing object. We can ensure that a method is not a transformer only by using const in its heading.

Wouldn't it be easier to just make the babyName field public and to assign a new value to it without calling a method? Yes, but that would destroy the encapsulation of the BirthRecord class. Making the change through a transformer preserves encapsulation because it permits us to employ data and control abstraction. For example, we could later enhance this transformer to check that the new name contains only alphabetic characters.

The second way to change the name assumes that BirthRecord is an immutable class. We create a new record, copy into it all of the information except the name from the old record, and insert the new name at that point. For example, the following is a constructor that takes another BirthRecord object as an argument, and automatically does the copying:

```
BirthRecord( BirthRecord oldRecord, // Constructor
               Name newName )
{
    dateOfBirth = oldRecord.dateOfBirth;
    timeOfBirth = oldRecord.timeOfBirth;
    mothersName = oldRecord.mothersName;
    fathersName = oldRecord.fathersName;
    babyName = newName; // Change name to new name
    babyWeight = oldRecord.babyWeight;
    babyLength = oldRecord.babyLength;
    babyGender = oldRecord.babyGender;
}
```

We would then update the birth record as follows:

```
BirthRecord updatedBaby( newBaby, someName );
```

Note that this statement doesn't change the old object, but rather it creates a new object containing the required information from the old object, together with the new name.

As you can see, using the transformer is simpler. It is also much faster for the computer to call a method that assigns a new value to a field than to create a whole new object.

## SOFTWARE MAINTENANCE CASE STUDY: Comparing Two TimeOfDay Objects

### MAINTENANCE TASK: The TimeOfDay class has two Boolean functions: LessThan and Equal. You are asked to enhance this class with a Boolean function that compares two TimeOfDay objects and returns the value of an enumerated type that describes the relationship between the instance and the parameter. The return type of this function must be a member of RelationType, an enumeration type with three values:

```
enum RelationType {BEFORE, SAME, AFTER};
```

If the object to which the function is applied comes before the parameter object, the function returns BEFORE. If the instance object comes after the parameter object, the function returns AFTER. Otherwise, the function returns SAME.

You may wonder why the enumeration type doesn’t have EARLIER, SAME, and LATER values, which would make more sense with time. But we are designing RelationType to make sense in comparing almost anything from money to names to dates—another example of abstraction at work again, and especially in the service of reuse.

This looks easy. The following algorithm should work:

```
ComparedTo(in otherTime)
Return value: RelationType

IF (timeLessThan(otherTime))
   Return BEFORE
ELSE IF (otherTime.LessThan(time))
   Return AFTER
ELSE
   Return SAME
```

This certainly works, but the TimeOfDay class seems to be a work in progress, so why not remove the LessThan and Equal functions and keep just the ComparedTo function? You check with the person asking for the enhancement and she says that this was her plan all along.

Now the algorithm has to be rewritten so that it does not depend on LessThan. First we compare to see if hours is greater or less than the hours in the other time. If it is neither, then it is equal and we go on to repeat the comparison for minutes. If the minutes are equal, we test the seconds. At each stage we either return BEFORE or AFTER or we go on to the next stage, until we get to seconds. Then, if the seconds are also equal, we return SAME.

```
ComparedTo(in otherTime)
Return value: RelationType

IF (hours < otherTime.hours)
   Return BEFORE
ELSE IF (hours > otherTime.hours)
   Return AFTER
ELSE IF (minutes < otherTime.minutes)
   Return BEFORE
ELSE IF (minutes > otherTime.minutes)
    Return AFTER
ELSE IF (seconds < otherTime.seconds)
    Return BEFORE
ELSE IF (seconds > otherTime.seconds)
    Return AFTER
ELSE
    Return SAME
```

If RelationType is going to be used with other classes, then its declaration should be put into a header file and included in the TimeOfDay class. Here is the revised class and a client class that creates and manipulates the new version.

```
File RelationType.h
enum RelationType { BEFORE, SAME, AFTER};
```

Here is the revised TimeOfDay.h specification file:

```
//////////////////////////////////////////////////////////
// SPECIFICATION FILE (TimeOfDay.h)                     //
// This file gives the specification of a TimeOfDay abstract data
// type as revised to show object-oriented features and a
// comparison function.                                   //
//////////////////////////////////////////////////////////
#include "RelationType.h"
class TimeOfDay
{
public:
// Constructors
TimeOfDay();
// Post: hours, minutes, and seconds have been set to 0
TimeOfDay(int initHours, int initMinutes, int initSeconds);
// Pre: 0 <= hours < 23, 0 <= minutes <= 59, 0 <= seconds <= 59
// Post: Time is set according to the incoming parameters
// Knowledge responsibilities
TimeOfDay Increment() const;
// Post: Returns a time that is the instance plus one.
// 23:59:59 wrapping around to 0:0:0
int GetHours() const;
// Returns hours
int GetMinutes() const;
// Returns minutes
int GetSeconds() const;
// Returns seconds
// Relation responsibilities
RelationType ComparedTo(TimeOfDay otherDay);
// Post: Returns BEFORE if instance comes before otherDay;
// Returns SAME if instance and otherDay are the same;
// Returns AFTER if instance comes after otherDay
private:
    int hours;
    int minutes;
    int seconds;
};
```

Here is the revised TimeOfDay.cpp implementation file:

```
///////////////////////////////////////////////////////////////////////
// IMPLEMENTATION FILE (TimeOfDay.cpp)
// This file implements the TimeOfDay member functions as revised.
///////////////////////////////////////////////////////////////////////
#include "TimeOfDay.h"
#include <iostream>

using namespace std;

TimeOfDay::TimeOfDay()
{
    hours = 0;
    minutes = 0;
    seconds = 0;
}

///////////////////////////////////////////////////////////////////////

TimeOfDay::TimeOfDay( int initHours, int initMinutes,
    int initSeconds)
{
    hours = initHours;
    minutes = initMinutes;
    seconds = initSeconds;
}

///////////////////////////////////////////////////////////////////////

TimeOfDay TimeOfDay::Increment() const
{
    // Create a duplicate of instance and increment duplicate
    TimeOfDay result(hours, minutes, seconds);
    result.seconds = result.seconds++; // Increment seconds
    if ( result.seconds > 59 ) // Adjust if seconds carry
    {
        result.seconds = 0;
        result.minutes = result.minutes++; // Adjust if minutes carry
        if ( result.minutes > 59 )
        {
            result.minutes = 0;
            result.hours = result.hours++;
        }
    }
    if ( result.hours > 23 ) // Adjust if hours carry
       result.hours = 0;
    }
    return result;
}
////////////////////////////////////////////////////////////////
int TimeOfDay::GetHours() const
{ // return hours; }
////////////////////////////////////////////////////////////////
int TimeOfDay::GetMinutes() const
{ // return minutes; }
////////////////////////////////////////////////////////////////
int TimeOfDay::GetSeconds() const
{ // return seconds; }
////////////////////////////////////////////////////////////////
RelationType TimeOfDay::ComparedTo( TimeOfDay otherTime )
{
   if ( hours < otherTime.hours )
      return BEFORE;
   else if ( hours > otherTime.hours )
      return AFTER;
   else if ( minutes < otherTime.minutes )
      return BEFORE;
   else if ( minutes > otherTime.minutes )
      return AFTER;
   else if ( seconds < otherTime.seconds )
      return BEFORE;
   else if ( seconds > otherTime.seconds )
      return AFTER;
   else
      return SAME;
}
```

Here is a driver program to demonstrate use of the new TimeOfDay class:

```
////////////////////////////////////////////////////////////////
// This program creates two time objects and manipulates them using
// get functions and a comparison function.
////////////////////////////////////////////////////////////////
#include <iostream>
#include "TimeOfDay.h" // For TimeOfDay class
```
