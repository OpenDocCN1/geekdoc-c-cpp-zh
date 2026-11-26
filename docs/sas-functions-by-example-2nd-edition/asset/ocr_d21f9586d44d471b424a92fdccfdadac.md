# Program 13.1: Using the SYMPUT and SYMPUTX CALL routines to assign a value to a macro variable during the execution of a DATA step

```
**Primary functions: SYMPUT and SYMPUTX;
data test;
   input String $char10.;
   call symput("Notx",String);
   call symputx("Yesx",String);
   datalines;
abc
;
data _null_;
   Nostrip = " " || "&Notx" || " .";
   Strip = " " || "&Yesx" || ".";
   put "Value of Nostrip is " Nostrip;
   put "Value of Strip is " Strip;
run;
```

# Explanation

The value of STRING is three blanks, followed by the letters abc, followed by four blanks. When CALL SYMPUT is used to assign this value to the macro variable NOTX, the leading and trailing blanks are included in the value; when CALL SYMPUTX is used, the leading and trailing blanks are stripped. To see that this is the case, examine the results of the DATA _NULL_ step. It concatenates colons to the beginning and end of the macro variable so that the blanks can be visualized. Here are the two lines sent to the SAS log:

```
Value of Nostrip is : abc :
Value of Strip is :abc:
```

# Program 13.2: Passing DATA step values from one step to another, using macro variables created by CALL SYMPUT and CALL SYMPUTX

```
**Primary functions: SYMPUT and SYMPUTX
**Other functions: STRIP and PUT;
data sum;
   infile "c:\\books\\functions\\data.dta" end=last;
   input n @@;
   sum + n;
   count + 1;
   if last then do;
```