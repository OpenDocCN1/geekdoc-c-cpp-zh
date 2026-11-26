# Explanation

The VLENGTH function is used to determine the storage length for the variables in the SAS data set. A portion of the output to the SAS log is shown next. Notice in particular that the length of PAD (5) is the storage length, not the value returned by the LENGTH function.

```
L_x=8
L_y=4
L_char=3
L_long=33
L_pad=5
L_name=20
```

# Function: VNAME

**Purpose:** To return the name of a SAS variable. It is most useful when you want to determine which variable a specific array element is referencing. Note there is also a CALL routine with the same name that accomplishes the same task.

**Syntax:** `VNAME (variable-reference)`

`variable-reference` is usually an array element. You should use a LENGTH statement to hold the result of this function. Otherwise, the result will be a character variable of length 200.

# Examples

For these examples, the statement ARRAY NUMS[*] X2-X3 Y Z; was submitted previously.

| Function | Returns |
|---|---|
| VNAME (NUM[4]) | "Y" |
| VNAME (NUM[2]) | "X2" |

# Program 15.4: Program to replace all numeric values of 999 with a SAS missing value and to provide a list of variable names where the changes were made

```
**Primary functions: VNAME, SYMPUTX
**Other functions: DIM, MISSING;
**This data step determines the number of numeric
variables in the data set and assigns it to a macro variable (N);
```