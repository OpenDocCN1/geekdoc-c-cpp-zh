option. This option was mentioned in Chapter 5, “The REPLAY Statement,” without supporting examples. This is the time to demonstrate the option. When you use the / ACTIVETITLE option in the REPLAY statement, you override the stored titles in favor of the current SAS titles. Program 7.11 shows the Active Titles when printing out the plot for SEX=M.

```
Program 7.11: The ACTIVETITLE Option Uses Global SAS TITLE Values for Replay
ods pdf file="program_7.11.pdf";
options nodate;
proc document name=mylib.chap7;
   title1 'Replay #3: Demonstrating the Active Title';
   title2 'Fit Plot for Sex=M only';
   dir examples\reg;
   replay fitplotreg / activetitle;
   replay;
   quit;
ods pdf close;
```

Output 7.10: The Current SAS Titles

![](bbox=[0.02, 0.26, 0.83, 0.65])