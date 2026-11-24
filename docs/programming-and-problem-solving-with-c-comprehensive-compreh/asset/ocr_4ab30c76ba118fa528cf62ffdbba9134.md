For example, when an **ExtendedEntry** object is created, the constructor for the Entry class is called first. This action triggers calls to the constructors for its Name and TimeOfDay members. After that, the body of Entry’s constructor is executed, which is empty. Then the body of ExtendedEntry’s constructor is executed, which also happens to be empty.

# SOFTWARE MAINTENANCE CASE STUDY: Extending TimeOfDay with Support for a Time Zone

Maintenance Task: You’ve been given the task to modify the TimeOfDay class so that it includes the time zone within the continental United States. You are to represent the time zone as private data, using a variable of an enumeration type indicating the time zone—EST for Eastern Standard Time, CST for Central Standard Time, MST for Mountain Standard Time, and PST for Pacific Standard Time.

Existing Code: Before embarking on our solution to this task, we should review at least the public interface to the class we are preparing to extend. As you’ll see, inheritance often enables us to add functionality to an existing class without looking any further than its interface.

TimeOfDay provides two constructors; separate getter functions for hours, minutes, and seconds; an observer that returns a new TimeOfDay that has been incremented by one second; and another observer that allows us to compare two TimeOfDay objects.

```
// Constructors
TimeOfDay();
// Post: hours, minutes, and seconds have been set to 0
TimeOfDay( int initHours, int initMinutes, int initSeconds );
// Pre: 0 <= hours <= 23, 0 <= minutes <= 59, 0 <= seconds <= 59
// Post: Time is set according to the incoming parameters

// Knowledge responsibilities
TimeOfDay Increment() const;
// Post: Returns a time that is the instance plus one,
//       with 23:59:59 wrapping around to 0:0:0
int GetHours() const;
// Returns hours
int GetMinutes() const;
// Returns minutes
int GetSeconds() const;
// Returns seconds
RelationType ComparedTo( TimeOfDay otherDay ) const;
// Post: Returns BEFORE if instance comes before otherDay;
//       Returns SAME if instance and otherDay are the same;
//       Returns AFTER if instance comes after otherDay
```