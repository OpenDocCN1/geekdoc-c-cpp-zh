# Table 9.12 SAS Log

47 %let a=one;
48 %let b=two;
49 %let c=%nrstr(aa*bb);
50
51 %put C: &c;
C: aa*bb
52 %put With %SCAN: %scan(&c,1,*);
With %SCAN: one
53 %put With %QSCAN: %qscan(&c,1,*);
With &QSCAN: =in

# Using SAS Functions with Macro Variables

# The %SYSFUNC Function

You have learned that by using the automatic macro variables SYSDATE9 and SYSTIME you can include the date and time in a title:

```
title1 "Report Produced on &sysdate9";
title2 "at &systime";
```

Report Produced on 20APR2011
at 08:37

SYSDATE9 represents the date on which the SAS session started, and SYSTIME represents the time at which the SAS session started. Suppose you would rather see the date in some other format, or suppose you would rather see the current date or time. You can use the %SYSFUNC function to execute other SAS functions as part of the macro facility.

General form,%SYSFUNC function:

```
%SYSFUNC (function (argument(s)) <,format>)
```

where
function is the name of the SAS function to execute.

argument(s)
is one or more arguments that are used by function. Use commas to separate all arguments. An argument can be a macro variable reference or a text expression that produces arguments for a function.

format
is an optional format to apply to the result of function. By default, numeric results are converted to a character string using the BEST12. format, and character results are used as they are, without formatting or translation.

All SAS functions can be used with %SYSFUNC except