```
proc sql;
   select distinct e.firstname, e.lastname
   from sasuser.flightschedule as a,
        sasuser.staffmaster as b,
        sasuser.payrollmaster as c,
        sasuser.supervisors as d,
        sasuser.staffmaster as e
   where a.date='04MAR2000'd and
         a.destination='CPH' and
         a.empid=b.empid and
         a.empid=c.empid and
         d.jobcategory=substr(c.jobcode,1,2)
         and d.state=b.state
         and d.empid=e.empid;
```

| FirstName | LastName |
| :--- | :--- |
| DEBORAH | YOUNG |
| JASPER | MARSHBURN |
| ROGER | DENNIS |
| SHARON | DEAN |
| SIMON | RIVERS |

Technique 2, which uses a multi-way join, provides a more efficient solution to the problem than Technique 1. In a multi-way join, PROC SQL joins two tables at a time and performs the joins in the most efficient order (the order that will minimize the size of the Cartesian product). This multi-way join code is more difficult to build step-by-step than the code in Technique 1.

Note that Sasuser.Staffmaster is read two separate times in this query: this is the reflexive join. As you can see in the FROM clause, Sasuser.Staffmaster is assigned a different table alias each time it is read: first b, then e. The table is read the first time (alias b) to look up the states of the Copenhagen crew members, the second time (alias e) to look up the names of the supervisors.

# Example: Technique 3 (Traditional SAS Programming)

| Task | List the names of supervisors for the crew on the flight to Copenhagen on March 4, 2000. |
| :--- | :--- |
| Data | Sasuser.Flightschedule (EmpID, Date, Destination) |
| | Sasuser.Staffmaster (EmpID, FirstName, LastName, State) |
| | Sasuser.Payrollmaster (EmpID, JobCode) |
| | Sasuser.Supervisors (EmpID, State, JobCategory) |

Note: Supervisors live in the same state as the employees they supervise. There is one supervisor for each state and job category.

For comparison, look at the traditional SAS programming that can be used to solve this problem. The code is shown below, followed by the output.

```
/* Find the crew for the flight. */
proc sort data=sasuser.flightschedule (drop=flightnumber)
          out=crew (keep=empid);
   where destination='CPH' and date='04MAR2000'd;
   by empid;
run;
```

```
/* Find the State and job code for the crew. */
```