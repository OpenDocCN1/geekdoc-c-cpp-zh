```
Using the macro:
data uselt;
   %nobs(Dsn=test);
   put Nobs=;
run;
```

# Explanation

This short macro first checks to see that the data set exists, using the EXIST function. If it does, you open the data set and determine the number of observations, using the ATTRN function. If the data set does not exist, NOBS is set to a missing value. Finally, the CLOSE function closes the data set. You might want to create a macro variable (using CALL SYMPUT) with this value so you could conditionally execute SAS code, depending on the number of observations in a SAS data set. The following single line is written to the SAS log by this program:

Nobs=3

See Program 14.3 for an additional sample program.

# Function: DSNAME

**Purpose:** To return the SAS data set name associated with a SAS data set ID (returned by the OPEN function).

**Syntax:** `DSNAME (dsid)`

dsid is the SAS data set ID returned by the OPEN function.

# Examples

For this example, the statement OSCAR = OPEN ("TEST") ; was previously submitted.

| Function | Returns |
|---|---|
| DSNAME (OSCAR) | TEST |