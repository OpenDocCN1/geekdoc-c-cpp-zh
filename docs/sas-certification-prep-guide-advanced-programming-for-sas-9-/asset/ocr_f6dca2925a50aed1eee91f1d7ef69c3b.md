# Example

Suppose you want to generate a report of enrollment at each training center as listed in the data set Sasuser.All. You can specify your macro program so that if a specific course is requested, the macro will insert a WHERE ALSO statement in order to restrict the report to that course. This example also customizes the second title line based on whether a course was selected, as follows:

```
%macro attend(crs,start=01jan2001,stop=31dec2001);
%let start=%upcase(&start);
%let stop=%upcase(&stop);
proc freq data=sasuser.all;
where begin_date between "&start"d and "&stop"d;
table location / nocum;
title "Enrollment from &start to &stop";
%if &crs %then %do;
title2 "for All Courses";
%end;
%else %do;
title2 "for Course &crs only";
where also course_code="&crs";
%end;
run;
%mend;
```

Note: In the program above, the %IF statement %if &crs is true when crs has a value of null.

Suppose you submit the following call, which specifies a specific course:

```
%attend(C003)
```

This call results in the following output. Notice that the second title has been written according to the %ELSE %DO statement in the macro.

![](bbox=[0.283, 0.613, 0.793, 0.853])