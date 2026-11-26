# Example: Using the LABEL Option in the PROC PRINT Statement

In the PROC PRINT step below, the variable name WalkJogRun is displayed with the label Walk/Jog/Run. Note that the LABEL option is in the PROC PRINT statement.

```
proc print data=cert.therapy label;
   label walkjogrun='Walk/Jog/Run';
run;
```

# Output 6.12 PROC PRINT Output with LABEL Option (partial output)

| Obs | Date | AerClass | Walk/Jog/Run | Swim |
|---|---|---|---|---|
| 1 | JAN2012 | 56 | 78 | 14 |
| 2 | FEB2012 | 32 | 109 | 19 |
| ... more observations. ... | | | | |
| 20 | AUG2013 | 63 | 65 | 53 |
| 21 | SEP2013 | 60 | 49 | 68 |
| 22 | OCT2013 | 78 | 70 | 41 |
| 23 | NOV2013 | 82 | 44 | 58 |
| 24 | DEC2013 | 93 | 57 | 47 |

If you omit the LABEL option in the PROC PRINT statement, PROC PRINT uses the name of the column heading, walkjogrun, even though you specified a value for the variable.

# Example: Using Multiple LABEL Statements

The following example illustrates the use of multiple LABEL statements.

```
proc print data=cert.admit label;    /*1*/
   var age height;
   label age='Age of Patient';       /*2*/
   label height='Height in Inches';  /*3*/
run;
```

+   1. Use the LABEL option with the PROC PRINT statement. If you omit the LABEL option in the PROC PRINT statement, PROC PRINT uses the variable name.
+   2. You can assign labels in separate LABEL statements. In this example, label the variable Age as Age of Patients.
+   3. This is the second LABEL statement in this example. Label the variable Height as Height in Inches.