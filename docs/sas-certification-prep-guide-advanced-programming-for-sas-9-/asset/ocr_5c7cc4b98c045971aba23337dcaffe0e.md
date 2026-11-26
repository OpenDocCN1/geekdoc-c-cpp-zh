| Global Symbol Table |
|---|
| TEACH1 | Hallis, Dr. George |
| TEACH2 | Wickam, Dr. Alice |
| TEACH3 | Forest, Mr. Peter |

Then, you can reference one of these variables when a course number is designated. If you designate a course number in a %LET statement, you can use multiple ampersands in order to create a reference to the `teachn` macro variable that corresponds to the current course number.

```
%let crs=3;
proc print data=sasuser.register noobs;
   where course_number=&crs;
   var student_name paid;
   title "Roster for Course &crs";
   title2 "Taught by &&teach&crs";
run;
```

The SAS log shows the steps that lead to the resolution of the reference &&teach&crs.

# Table 10.6 SAS LOG

```
65  %let crs=3;
66  proc print data=sasuser.register noobs;
67     where course_number=&crs;
SYMBOLGEN:  Macro variable CRS resolves to 3
68     var student_name paid;
SYMBOLGEN:  Macro variable CRS resolves to 3
69     title "Roster for Course &crs";
SYMBOLGEN:  &crs resolves to 3.
SYMBOLGEN:  Macro variable CRS resolves to 3
SYMBOLGEN:  Macro variable TEACH3 resolves to Forest, Mr. Peter.
70     title2 "Taught by &&teach&crs";
71     run;
```

This is the output from the example.