| Function | Returns |
|---|---|
| VARLABEL(DSID, 3) | The label assigned to the 3rd variable in the data set with identifier DSID: Date of Birth. |
| VARLABEL(DSID, VARNUM(DSID, "DOB")) | The label assigned to the variable GENDER in the data set with identifier DSID: Date of Birth. |

See Program 14.4 for a sample program.

# **Function: VARLEN**

**Purpose:** To determine the storage length for a SAS data set variable.

**Syntax:** `VARLEN (dsid, var-number)`

`dsid` is the SAS data set ID returned by the OPEN function.

`var-number` is a number reflecting the variable's order in the SAS data set. This number is returned by the VARNUM function. You can also inspect the output from PROC CONTENTS.

# **Examples**

For this example, the statement `DSID = OPEN("TEST") ;` was previously submitted.

| Function | Returns |
|---|---|
| VAREN(DSID, 6) | The length format for the 6th variable in the data set with identifier DSID: 10. |
| VAREN(DSID, VARNUM(DSID, "F_NAME")) | The length for the variable F_NAME in the data set with identifier DSID: 10. |