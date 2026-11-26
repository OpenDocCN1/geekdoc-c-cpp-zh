| Location | Begin | Instructor |
|---|---|---|
| Dallas | 26FEB2001 | Hallis, Dr. George |
| Boston | 17SEP2001 | Tally, Ms. Julia |
| Seattle | 25FEB2002 | Hallis, Dr. George |

This is the output from the second PROC PRINT step.

| Location | Begin | Instructor |
|---|---|---|
| Dallas | 04DEC2000 | Wickam, Dr. Alice |
| Boston | 11JUN2001 | Wickam, Dr. Alice |
| Seattle | 03DEC2001 | Wickam, Dr. Alice |

The program in this section is more efficient than the program shown in the previous section since the Sasuser.Courses data set is read only once in the latest example. However, there is still room for improvement.

# # Referencing Macro Variables Indirectly

# ## Introduction

In the last example, you saw how to use the SYMPUT routine to create a series of macro variables whose names are based on the values of Course_code. However, you still needed to modify the TITLE statement in each PROC PRINT step in order to print output for each course.

Suppose you want to write a PROC PRINT step that you can reuse without any modification to print information about each course. You can do this by using an indirect reference in the TITLE statement.

```
data _null_;
 set sasuser.courses;
 call symput(course_code,trim(course_title));
run;

%let crsid=C002;
proc print data=sasuser.schedule noobs label;
 where course_code="&crsid";
 var location begin_date teacher;
 title1 "Schedule for ????";
run;
```