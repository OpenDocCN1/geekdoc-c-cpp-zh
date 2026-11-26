Table 7.1 SAS Log

| Line | Content |
|------|---------|
| 1 | proc sql; |
| 2 | create view sasuser.favview as |
| 3 | select lastname, firstname, gender, |
| 4 | int((today()-datebirth)/365.25) |
| 5 | as Age, |
| 6 | substr(jobcode,3,1) as Level, |
| 7 | salary |
| 8 | from sasuser.payrollmaster, |
| 9 | sasuser.staffmaster |
| 10 | where jobcode contains 'FN' and |
| 11 | staffmaster.emplids |
| 12 | payrollmaster.emplids; |
| | NOTE: SQL view SASUSER.FAVVIEW has been defined. |

It is helpful to give a PROC SQL view a name that easily identifies it as a view. For example, Favview or Fav.

Note: In the Windows and UNIX operating environments, the default extension for PROC SQL views (and DATA step views) is .sas7bvw.

# Using PROC SQL Views

You can use a view in a subsequent PROC SQL step, or later in the same step, just as you would use an actual SAS table. In the following example, the PROC SQL view Sasuser.Favview is used in a query. Because the query stored in the view calculates the age of each flight attendant based on the current date, the resulting output from this PROC SQL step shows each flight attendant's age as of the current date. If Sasuser.Favview were a static table, instead of a view, the age shown for each flight attendant would never change.

```
proc sql;
select *
from sasuser.favview;
```

Partial output is shown below.