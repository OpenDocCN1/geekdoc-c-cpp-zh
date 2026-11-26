+   - Five records were read from the infile 'C:\Users\Student1\cert\boot.csv'
+   - The SAS data set work.shoes was created with five observations and seven variables.

# Log 4.2 SAS Log

```
NOTE: The infile 'C:\Users\Student1\cert\boot.csv' is:
      Filename=C:\Users\Student1\cert\boot.csv,
      RECFM=V,LRECL=32767,File Size (bytes)=657,
      Last Modified=25Jun2018:13:37:49,
      Create Time=25Jun2018:13:37:49

NOTE: 5 records were read from the infile
      'C:\Users\Student1\cert\boot.csv'.
      The minimum record length was 51.
      The maximum record length was 81.
      The data set WORK.SHOES has 5 observations and 7
      variables.

NOTE: DATA statement used (Total process time):
      real time           0.01 seconds
      cpu time            0.00 seconds

5 rows created in WORK.SHOES from
C:\Users\Student1\cert\boot.csv.

NOTE: WORK.SHOES data set was successfully created.

NOTE: The data set WORK.SHOES has 5 observations and 7
      variables.

NOTE: PROCEDURE IMPORT used (Total process time):
      real time           0.05 seconds
      cpu time            0.04 seconds
```

# Printing the Data Set

The messages in the log seem to indicate that the PROC IMPORT step correctly accessed the external data file. But it is a good idea to look at the five observations in the new data set before reading the entire external data file. The system option OBS=5 is still in effect, so you do not have to specify it again. You can submit a PROC PRINT step to view the data.

Data sets are assigned to the default Work library when the library reference is omitted. The example stored the Shoes data set in the temporary library, Work.

The following PROC PRINT step prints the Work.Shoes data set.

```
proc print data=work.shoes;
run;
```

The PROC PRINT output indicates that the variables in the Work.Shoes data set were read correctly for the first five records.