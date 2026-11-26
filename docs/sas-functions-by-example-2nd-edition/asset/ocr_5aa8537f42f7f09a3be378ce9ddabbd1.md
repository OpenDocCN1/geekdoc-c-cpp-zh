# Program 14.5: Determining a variable name, given its position in a SAS data set and vice versa

```
**Primary functions: OPEN, VNAME, VARNUM, CLOSE;
data _null_;
   ID = open("test");
   Var_name = vname(ID,1);
   Var_pos = varnum(ID,"DOB");
   RC = close(ID);
   put "The name of the 1st variable in data set test is: " Var_name /
       "The position of variable DOB is: " Var_pos;
run;
```

# Explanation

The data set TEST is opened with the OPEN function, and the data set identifier is assigned to the variable called ID. The VARNAME function returns the variable name assigned to the first variable in the data set TEST, and the VARNUM function returns the position of the variable DOB in the data set TEST. The following two lines are written to the SAS log:

> The name of the 1st variable in data set test is: X3
> The position of variable DOB is: 3

# Function: VARTYPE

**Purpose:** To determine if a SAS data set variable is character or numeric. For character variables, the function returns a "C" and for numeric variables it returns an "N".

```
**Syntax:** VARTYPE (dsid, var-number)
```

dsid is the SAS data set ID returned by the OPEN function.
var-number is a number reflecting the variable's order in the SAS data set. This number is returned by the VARNUM function. You can also inspect the output from PROC CONTENTS.