1. According to the data set descriptions below, which of the variables listed qualify as BY variables for a DATA step match-merge?

| Variable | Type | Length | Description |
|---|---|---|---|
| Code | char | 5 | Department code |
| Totemps | num | 3 | Total number of employees |
| Region | char | 4 | Location of the department |
| Manager | num | 5 | Employee ID number |

| Variable | Type | Length | Description |
|---|---|---|---|
| IDnum | num | 5 | Employee ID number |
| Name | char | 20 | Employee name |
| Division | char | 3 | Division abbreviation |
| Hiredate | num | 8 | Date of hire |
| Supervisor | char | 20 | Name of supervisor |

+   a. Code and IDnum

+   b. Manager and Supervisor

+   c. Manager and IDnum

+   d. There are no variables that are common to both of these data sets.

2. Suppose you want to merge Dataset1, Dataset2, and Dataset3. Also suppose that Dataset1 and Dataset2 have the common variable Startdate, Dataset2 and Dataset3 have the common variable Instructor, and that these data sets have no other common variables. How can you use a DATA step to merge these three data sets into one new data set?

+   a. You use a MERGE statement in one DATA step to merge Dataset1, Dataset2, and Dataset3 by Startdate and Instructor.

+   b. You sort Dataset1 and Dataset2 by Startdate and merge them into a temporary data set in a DATA step. Then you sort the temporary data set and Dataset3 by Instructor and merge them into a new data set in a DATA step.

+   c. You can merge these data sets only with a PROC SQL step.

+   d. You cannot merge these three data sets at all because they do not have a common variable.

3. Which of the following programs correctly creates a table with the results of a PROC SQL inner join matched on the values of empcode?

```
proc sql;
select newsals.empcode allemps.lastname
newsals.salary contrib.amount
from sasuser.allemps, sasuser.contrib,
sasuser.newsals
where empcode=allemps.empid
and empcode=contrib.empid;
quit;
```

```
proc sql;
create table usesql as
select newsals.empcode allemps.lastname
newsals.salary contrib.amount
```