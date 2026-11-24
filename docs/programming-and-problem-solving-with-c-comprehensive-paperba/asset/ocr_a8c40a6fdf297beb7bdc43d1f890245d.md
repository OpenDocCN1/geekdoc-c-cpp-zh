# SOFTWARE MAINTENANCE CASE STUDY: Comparing Two TimeOfDay Objects

MAINTENANCE TASK: The TimeOfDay class has two Boolean functions: LessThan and Equal. You are asked to enhance this class with a Boolean function that compares two TimeOfDay objects and returns the value of an enumerated type that describes the relationship between the instance and the parameter. The return type of this function must be a member of RelationType, an enumeration type with three values:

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
```