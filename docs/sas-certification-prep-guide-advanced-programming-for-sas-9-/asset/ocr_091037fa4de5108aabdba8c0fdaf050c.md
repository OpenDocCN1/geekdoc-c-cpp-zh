```
proc sql;
   select firstname, lastname
   from sasuser.staffmaster
   where empid in
   (select empid
    from sasuser.supervisors as m,
     sasuser.substr(jobcode,1,2)
     as JobCategory,
     state
    from sasuser.staffmaster as s,
     sasuser.payrollmaster as p
    where s.empid=p.empid
      and s.empid in
      (select empid
       from sasuser.flightschedule
       where date='04mar2000'd
         and destination='CPH'))
     as c
   where m.jobcategory=c.jobcategory
     and m.state=c.state);
```

| FirstName | LastName |
|---|---|
| SHARON | DEAN |
| ROGER | DENNIS |
| JASPER | MARSHBURN |
| SIMON | RIVERS |
| DEBORAH | YOUNG |

Note that the output has five rows, one for each supervisor. The duplicate name of a supervisor has been eliminated.

Technique 1 produces a PROC SQL query that includes

+   - four SELECT statements
+   - four tables, each read separately.

This program is not optimized and, in addition, includes complex code that is likely to take a long time to write.

# Example: Technique 2 (PROC SQL Multi-way Join with Reflexive Join)

| Task | List the names of supervisors for the crew on the flight to Copenhagen on March 4, 2000. |
|---|---|
| Data | Sasuser.Flightschedule (EmpID, Date, Destination) |
| | Sasuser.Staffmaster (EmpID, FirstName, LastName, State) |
| | Sasuser.Payrollmaster (EmpID, JobCode) |
| | Sasuser.Supervisors (EmpID, State, JobCategory) |

Note: Supervisors live in the same state as the employees they supervise. There is one supervisor for each state and job category.

You can also solve this problem by using a multi-way join with a reflexive join (joining a table to itself). The code is shown below: