```
d. data new;
set sasuser.all;
if locations='Boston' then do;
symput(region, East);
end;
else
symput(region, West);
end;
run;
```

# 3. The SYMPUT routine cannot

+   a. be used to assign a data set variable as a value to a macro variable.
+   b. create a series of macro variables in one DATA step.
+   c. automatically convert a numeric value to a character value when used to assign a value to a macro variable in a DATA step.
+   d. be used to assign a numeric value to a macro variable in an SCL program.

4. Which of the following programs correctly creates a series of macro variables whose names are values of the data set variable Course_code, then indirectly references one of those macro variables in a later step?

```
a. data null_;
set sasuser.courses;
call symput(course_code, trim(course_title));
%let crsid=005;
proc print data=sasuser.schedule noobs label;
where course_code="&crsid";
var location begin_date teacher;
title1 "Schedule for sc005";
run;
```

```
b. data null_;
set sasuser.courses;
call symput(course_code, trim(course_title));
run;
%let crsid=005;
proc print data=sasuser.schedule noobs label;
where course_code="&crsid";
var location begin_date teacher;
title1 "Schedule for &&crsid";
run;
```

```
c. data null_;
set sasuser.courses;
call symput('course_code', trim(course_title));
run;
%let crsid=005;
proc print data=sasuser.schedule noobs label;
where course_code="&crsid";
var location begin_date teacher;
title1 "Schedule for &&crsid";
run;
```

```
d. data null_;
set sasuser.courses;
call symget(course_code, trim(course_title));
run;
```