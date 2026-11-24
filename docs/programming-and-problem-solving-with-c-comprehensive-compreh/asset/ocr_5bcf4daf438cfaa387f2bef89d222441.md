virtue of what it does: It changes the information stored in an existing object. We can ensure that a method is *not* a transformer only by using **const** in its heading. Wouldn't it be easier to just make the **babysName** field **public** and to assign a new value to it without calling a method? Yes, but that would destroy the encapsulation of the **BirthRecord** class. Making the change through a transformer preserves encapsulation because it permits us to employ data and control abstraction. For example, we could later enhance this transformer to check that the new name contains only alphabetic characters.

The second way to change the name assumes that **BirthRecord** is an immutable class. We create a new record, copy into it all of the information except the name from the old record, and insert the new name at that point. For example, the following is a constructor that takes another **BirthRecord** object as an argument, and automatically does the copying:

```
BirthRecord (BirthRecord oldRecord, // Constructor
Name newName)
{
dateOfBirth = oldRecord.dateOfBirth;
timeOfBirth = oldRecord.timeOfBirth;
mothersName = oldRecord.mothersName;
fathersName = oldRecord.fathersName;
babyName = newName; // Change name to new_name
babysWeight = oldRecord.babysWeight;
babysLength = oldRecord.babysLength;
babysGender = oldRecord.babysGender;
}
```

We would then update the birth record as follows:
**BirthRecord updatedBaby(newBaby, someName);**
Note that this statement doesn't change the old object, but rather it creates a new object containing the required information from the old object, together with the new name.
As you can see, using the transformer is simpler. It is also much faster for the computer to call a method that assigns a new value to a field than to create a whole new object.

# Software Maintenance Case Study: Comparing Two TimeOfDay Objects

MAINTENANCE TASK: The TimeOfDay class has two Boolean functions: LessThan and