# Using Arithmetic Operators

+   1. The value of 26 % 4 * 3 is 18.
+   2. The value of 4 / 3 + 2 is 3.
+   3. If price is 4 and tax is 5, then the value of price - tax++ is -1.

The false statement is #1. The value of 26 % 4 * 4 is 3. The value of the first part of the expression '26 % 4 * 3' is 2, because 2 is the remainder when 4 is divided into 26. Then 2 * 3 is 6.

# Using the bool Data Type

Boolean logic is based on true-or-false comparisons. An int variable can hold millions of different values at different times, but a Boolean variable can hold only one of two values—true or false. You declare a Boolean variable by using type bool. The following statements declare and assign appropriate values to two bool variables:

```
bool isItMonday = false;
bool AreYouTired = true;
```

![](bbox=[0.08, 0.54, 0.15, 0.6])

If you begin a bool variable name with a form of the verb “to be” or “to do,” such as “is” or “are,” then you can more easily recognize the identifiers as Boolean variables when you encounter them within your programs.

You also can assign values based on the result of comparisons to Boolean variables. A comparison operator compares two items; an expression containing a comparison operator has a Boolean value. Table 2-4 describes the six comparison operators that C# supports.

| Operator | Description | true Example | false Example |
| :--- | :--- | :--- | :--- |
| < | Less than | 3 < 8 | 8 < 3 |
| > | Greater than | 4 > 2 | 2 > 4 |
| == | Equal to | 7 == 7 | 3 == 9 |
| <= | Less than or equal to | 5 <= 5 | 8 <= 6 |
| >= | Greater than or equal to | 7 >= 3 | 1 >= 2 |
| != | Not equal to | 5 != 6 | 3 != 3 |

Table 2-4 Comparison operators

> When you use “Boolean” as an adjective, as in “Boolean variable,” you usually begin with an uppercase B because the data type is named for Sir George Boole, the founder of symbolic logic, who lived from 1815 to 1864. The C# data type bool, however, begins with a lowercase “b.”