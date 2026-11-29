The compiler will *not* create a default constructor for a class that *explicitly* declares at least one constructor. In this case, if you want to be able to invoke the constructor with no arguments, you must declare a **parameterless constructor**—that is, one that's declared with no parameters or one in which all the parameters have default values (e.g., line 12 of Fig. 10.5). Like a default constructor, a parameterless constructor is invoked with *empty parentheses*. If you call class Time2's three-argument constructor with no arguments, the compiler explicitly passes 0 to each parameter. If we omit from class Time2 a constructor that can be called with no arguments, clients of this class would not be able to create a Time2 object with the expression `new Time2()`. If a class provides both a parameterless constructor *and* a constructor with a default argument for all of its parameters, the compiler will use the parameterless constructor when you pass no arguments to the constructor.

# 10.7 Composition

A class can have objects of values types or references to objects of other classes as members. This is called **composition** and is sometimes referred to as a *has-a* relationship. For example, an object of class AlarmClock needs to know the current time *and* the time when it's supposed to sound its alarm, so it's reasonable to include *two* references to Time objects in an AlarmClock object.

> Software Engineering Observation 10.8
> One form of software reuse is composition, in which a class contains references to other objects. Recall that classes are reference types. A class can have a property of its own type—for example, a Person class could have Mother and Father properties of type Person that reference other Person objects.

# 10.7.1 Class Date

Our example of composition contains three classes—Date (Fig. 10.7), Employee (Fig. 10.8) and EmployeeTest (Fig. 10.9). Class Date (Fig. 10.7) declares int instance variables month and day (lines 7–8) and *auto-implemented property* Year (line 9) to represent a date.

```
// Fig. 10.7: Date.cs
// Date class declaration.
using System;

public class Date
{
   private int month; // 1-12
   private int day; // 1-31 based on month
   public int Year { get; private set; } // auto-implemented property Year

   // constructor: use property Month to confirm proper value for month;
   // use property Day to confirm proper value for day
   public Date(int month, int day, int year)
   {
      Month = month; // validates month
```