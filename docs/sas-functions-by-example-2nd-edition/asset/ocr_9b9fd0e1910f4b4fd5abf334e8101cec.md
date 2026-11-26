```
Simple listing - today is Tuesday

x   y
7   5
1   2
3   4
9   8
```

Running this program on a Friday results in the following listing:

```
Complex statistics - Friday

The MEANS Procedure

Variable      N     Mean       Std Dev   Lower 95%   Upper 95%
                              CL for Mean CL for Mean

x             4     5.00       3.65      -0.81       10.81
y             4     4.75       2.50      0.77        8.73
```

# Program 13.5: A non-macro example of CALL EXECUTE

```
***Primary function: CALL EXECUTE;
data execute;
  String = 'proc print data=execute noobs;';
  title 'Listing of data set EXECUTE'; run;";
  drop String;
  infile 'c:\\books\\functions\\data2.dat' end=Last;
  input x;
  if Last then call execute(String);
run;
```

# Explanation

This program demonstrates how CALL EXECUTE can work with any SAS code. In this example, CALL EXECUTE executes the code stored in STRING after the DATA step has read in the last data value. The result of running this program is simply the output from the PROC PRINT as shown here: