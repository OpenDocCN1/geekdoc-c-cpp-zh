such as computing the number of days between dates. All of the complexity of dealing with leap years and the different number of days in the months is captured in formulas that convert between the conventional representation of a date and the Julian day. From the user's perspective, however, the methods of a **Date** object receive and return a date as two integers and a string. FIGURE 12.9 shows the two implementations, having the same external abstraction.

![](bbox=[0.25, 0.24, 0.75, 0.47])

# FIGURE 12.9 Data Abstraction Permits Different Internal Representations for the Same External Abstraction

In many cases, the external and internal representations are identical. We don't tell the user that, however, because we may want to change the implementation in the future. For example, we might initially develop a **Date** class using variables for the month, day, and year. Later, if we decide that a Julian day representation is more efficient, we can rewrite the implementation of the class. Because encapsulation has provided data abstraction, the change doesn't affect the client code.

This example also illustrates control abstraction. Suppose that the specification for the **Date** class says that it takes into account all of the special leap-year rules. In the Julian day implementation, only the Julian day conversion formulas handle those rules; the other responsibilities merely perform integer arithmetic on the Julian day number.

A user may assume that every **Date** responsibility separately deals with leap years. Control abstraction lets us program a more efficient implementation and then hide those details from the user.