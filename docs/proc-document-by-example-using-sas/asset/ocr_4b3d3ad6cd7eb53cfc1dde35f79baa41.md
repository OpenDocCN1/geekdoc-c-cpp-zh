# Data for Examples

As the first example of importing data sets into a document, consider the case of a small reference table that needs to be included in your report. Program 9.1 shows how you can make project documentation easier by storing the names of data sets that were used in your project. When people replay the document, they can see this table along with the other output that you replay. Such a table would be helpful in orienting others to the key data sets used to create your analyses. Other examples of useful things to store in a document might be a table explaining the meaning of codes that you used.

```
Program 9.1: A Reference Table for Importing into a Document
data setsused;
   label dsname = 'Data Set Name' comment = 'Description';
   length dsname $31 comment $60;
   infile datalines truncover;
   input dsname &$30. comment &$60.;
   datalines;
sashelp.fitness   Fitness Data
sashelp.snacks   Promotion Effectiveness Data for Snacks
sashelp.classfit   Fitness Data for the SASHELP.CLASS folks!
   ;
   run;

ods html style=htmlblue;
title 'Data Sets Used for This Project';
proc print data=sasused noobs;
run;
```

Output 9.1: A Small Reference Table

| dsname | comment |
|---|---|
| sashelp.fitness | Fitness Data |
| sashelp.snacks | Promotion Effectiveness Data for Snacks |
| sashelp.classfit | Fitness Data for the SASHELP.CLASS folks! |
| sashelp.cars | Mileage Data for Cars |