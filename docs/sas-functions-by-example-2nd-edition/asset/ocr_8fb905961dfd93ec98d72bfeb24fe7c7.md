# Program 14.4: Determining the format, label, and length attributes of a variable using the VARFMT, VARLEN, and VARNUM functions

```
***Primary functions: OPEN, VARFMT, VARNUM, VARLABEL, VARLEN, CLOSE;
data _null_;
   length Format Label $ 32;
   Dsid = open("test");
   Order = varnum(Dsid,"X3");
   Format = varfmt(Dsid,Order);
   Label = varlabel(Dsid,Order);
   Length = varlen(Dsid,Order);
   RC = close(Dsid);
   put Order= Format= Label= Length=;
run;
```

# Explanation

The OPEN function opens the data set TEST and assigns a data set identifier (DSID). The VARNUM function determines the order of variable X3 in the data set (1).

Note: When data set TEST was created, a LENGTH statement was placed at the top of the DATA step to assign a length for variable X3, thus making it the first variable in the data descriptor for the data set (see the following output).

The VARFMT function also returns the format (ROMAN) for variable X3. The VARLABEL function returns the label "Third X," and the VARLEN function returns a 4, the length assigned to the variable X3 by the aforementioned LENGTH statement in the DATA step. The following line is printed to the SAS log by this program:

Order=1 Format=ROMAN. Label="Third X Length=4

# Function: VARNAME

**Purpose:** To return the name of a SAS variable, given the order in the SAS data set. This number is returned by the VARNUM function. You can also inspect the output from PROC CONTENTS.

**Syntax:** VARNAME (dsid, var-number)

dsid is the SAS data set ID returned by the OPEN function.