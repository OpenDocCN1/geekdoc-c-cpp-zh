# Function: INT

Purpose: To remove the fractional part of a number.

Syntax: INT (numeric-value)

numeric-value is any SAS numeric variable, expression, or numerical constant. For positive arguments, this function is equivalent to the FLOOR function. Values within 10^12 of the value of an integer will return the value of the integer. For negative arguments, this function returns the next highest negative number (see examples below):

# Examples

| Function | Returns |
|---|---|
| INT(1.2) | 1 |
| INT(1.8) | 1 |
| INT(-1.2) | -1 |
| INT(-1.8) | -1 |

# Program 6.3: Using the INT function to compute age as of a person's last birthday

```
**Primary function: INT;
data ages;
    informat DOB mmddyy10.;
    input DOB @8.;
    Age = ('01jan2003'd - DOB)/365.25;
    Age_int = int(Age);
    format DOB mmddyy10.;
datalines;
10/21/1946 11/12/1956 6/7/2002 12/20/1966 3/6/1930 5/8/1980
;
title "Listing of Data Set AGES*";
proc print data=ages noobs;
run;
```