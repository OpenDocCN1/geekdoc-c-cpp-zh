The listing of these two data sets, output from PROC PRINT, is shown here:

```
Listing of Data Set TEST

                 Third       Date of     The     Second   First
                  X   Subject   Birth     first   X        Name      Last Name
                                                                     X

III               001   10/21/1946        1       2        George    Hincappie
VII               002   11/05/1956        9       8        Pincus    Zukerman
.                 007   01/01/1990        3       .        Jose      Juarez

Listing of Data Set MISS

 X   Y   A   Z1  Z2  Z3

1   2   abc 4   5   6
999 5   xyz 999 4   5
999 999 xxx 9   8   999
2   8   ZZZ 999 999 999
```

# Functions That Determine if SAS Data Sets Exist, and That Open and Close Files

# Function: EXIST

Purpose: To determine if a SAS data set exists. This is useful prior to opening the data set and attempting to determine data set attributes. The function returns a 1 if the data set exists and a 0 otherwise.

```
Syntax: EXIST(member-name <,type>)
```

member-name is a SAS data set name, a view, or a SAS catalog.

type is either data (default) or view.

Note: See the documentation in the Knowledge Base, available at http://support.sas.com/documentation for a list of other data types.