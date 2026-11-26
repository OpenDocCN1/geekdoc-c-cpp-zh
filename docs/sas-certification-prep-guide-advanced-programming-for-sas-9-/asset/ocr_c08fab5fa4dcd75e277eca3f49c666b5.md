# General Recommendations

+   - Position the subsetting IF statement in a DATA step as soon as is logically possible in order to save the most resources.

In the last comparative example you saw how a subsetting IF statement can be positioned in the DATA step so that no further statements are processed for that observation. Next, look at how different programming techniques can be used to

+   - create variables conditionally using DO groups
+   - create variables conditionally when calling functions.

Before viewing the sample code for these two comparative examples, review guidelines for using these techniques.

# Using Conditional Logic Efficiently

You can use conditional logic to change how SAS processes selected observations. Two techniques—IF-THEN/ELSE statements and SELECT statements—can be used interchangeably and perform comparably. Based on the characteristics of your data and depending on your environment, one of these techniques might give you better performance. Choose a technique that conserves your programming time and makes the program easiest to read.

| Technique | Action |
|---|---|
| IF-THEN/ELSE statement | executes a SAS statement for observations that meet specific conditions. |
| SELECT statement | executes one of several statements or groups of statements. |

Note: The number of conditions (values) tested and the type of variable tested affect CPU resources.

Use IF-THEN/ELSE statements when

+   - the data values are character values
+   - the data values are not uniformly distributed
+   - there are few conditions to check.

For best practices, follow these guidelines for writing efficient IF/THEN logic:

+   - For mutually exclusive conditions, use the ELSE IF statement rather than an IF statement for all conditions except the first.
+   - Check the most frequently occurring condition first, and continue checking conditions in descending order of frequency.
+   - When you execute multiple statements based on a condition, put the statements in a DO group.

Use SELECT statements when

+   - you have a long series of mutually exclusive conditions
+   - data values are uniformly distributed.

Before writing conditional logic, determine the distribution of your data values. You can use

+   - FREQ procedure to examine the distribution of the data values