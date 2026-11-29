# 3.2 Using SAS Functions

Sometimes a simple expression, using only arithmetic operators, does not give you the new value you are looking for. This is where functions are handy, simplifying your task because SAS has already done the programming for you. All you need to do is plug the right values into the function and out comes the result—like putting a dollar in a change machine and getting back four quarters.

![](bbox=[0.19, 0.29, 0.34, 0.55])

SAS has hundreds of functions in general areas including:

+   - Character
+   - Character String Matching
+   - Date and Time
+   - Descriptive Statistics
+   - Distance
+   - Financial

+   - Macro
+   - Mathematical
+   - Probability
+   - Random Number
+   - State and ZIP Code
+   - Variable Information

The next two sections give a sample of the most common SAS functions.

Functions perform a calculation on, or a transformation of, the arguments given in parentheses following the function name. SAS functions have the following general form:

```
```sas
function-name(argument, argument, ...)
```
```

All functions must have parentheses even if they don't require any arguments. Arguments are separated by commas and can be variable names, constant values such as numbers or characters enclosed in quotation marks, or expressions. The following statement computes Birthday as a SAS date value using the function MDY and the variables MonthBorn, DayBorn, and YearBorn. The MDY function takes three arguments, one each for the month, day, and year:

```
```sas
Birthday = MDY(MonthBorn, DayBorn, YearBorn);
```
```

Functions can be nested, where one function is the argument of another function. For example, the following statement calculates NewValue using two nested functions, INT and LOG:

```
```sas
NewValue = INT(LOG(10));
```
```

The result for this example is 2, the integer portion of the natural log of the numeric constant 10 (2.3026). Just be careful when nesting functions that each parenthesis has a mate.

Example Data from a pumpkin carving contest illustrate the use of several functions. The contestants' names are followed by their age, type of pumpkin (carved or decorated), date of entry, and the scores from five judges:

| Name | Age | Type | Date | Judge 1 | Judge 2 | Judge 3 | Judge 4 | Judge 5 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Alicia Grossman | 13 | c | 10-28-2012 | 7.8 | 6.5 | 7.2 | 8.0 | 7.9 |
| Matthew Lee | 9 | D | 10-30-2012 | 6.5 | 5.9 | 6.8 | 6.0 | 8.1 |
| Elizabeth Garcia | 10 | C | 10-29-2012 | 8.9 | 7.9 | 8.5 | 9.0 | 8.8 |
| Lori Newcombe | 6 | D | 10-30-2012 | 6.7 | 5.6 | 4.9 | 5.2 | 6.1 |
| Jose Martinez | 7 | d | 10-31-2012 | 8.9 | 9.5 | 10.0 | 9.7 | 9.0 |
| Brian Williams | 11 | c | 10-29-2012 | 7.8 | 8.4 | 8.5 | 7.9 | 8.0 |