Discussion: The approach in a language without inheritance would be to obtain the source code found in the TimeOfDay.cpp implementation file, analyze in detail how the class is implemented, and then modify and recompile the source code. This process has several drawbacks. If TimeOfDay is an off-the-shelf class on a system, the source code for the implementation is probably unavailable. Even if it is available, modifying this code may introduce bugs into a previously debugged solution. Access to the source code also violates a principal benefit of abstraction: Users of an abstraction should not need to know how it is implemented.

A better approach for adding this time zone feature to the TimeOfDay class is to use inheritance. Let's derive a new class from the TimeOfDay class and then specialize it. The new, extended time class—call it ExtTime—inherits the members of its base class, TimeOfDay. We'll need to modify the class constructors to accommodate a time zone value. The Increment function, which returns a time incremented by one second, does not need to be changed, but the comparison function does need to change because of the time zones.

Here is the specification of ExtTime:

```
enum ZoneType {PST, MST, CST, EST};
class ExtTime : public TimeOfDay
{
public:
    // Constructors
    ExtTime(int newHours, int newMinutes, int newSeconds,
            ZoneType newZone);
    ExtTime();     // setting time to 0:0:0 EST

    // Knowledge responsibilities
    ZoneType GetZone() const;
    // Returns the time zone
    RelationType ComparedTo(ExtTime otherTime) const;
    // Post: Returns
    // BEFORE if instance is earlier than otherTime;
    // SAME if they are identical;
    // AFTER if instance is later than otherTime

private:
    ZoneType zone;
};
```

Notice how few functions and data members are included in this specification. Two new constructors must be provided because the name of the new class is different from the name of its base class. The private part of ExtTime declares a new private member: zone. The private members of ExtTime, are, therefore, hours, minutes, seconds (all inherited from the base class, TimeOfDay), and zone.

All of the getters from TimeOfDay have been inherited, but we must add a new getter function for the zone member. ExtTime also inherits the Increment operation. Because a comparison that accounts for the time zone has a different semantic meaning than the original comparison, we provide a new ComparedTo function that overrides the version in the base class. FIGURE 15.6 pictures the relationship between the ExtTime and TimeOfDay classes.

Implementing the constructors for ExtTime is easy because the constructors for TimeOfDay handle most of the work. All we have to do is initialize the zone member. The getter for zone is also quite simple: It merely returns the value of the variable.

The only tricky thing about the implementation is ExtTime's ComparedTo function. If the two time zones are the same, then the times can be compared as before. If the time zones are different,