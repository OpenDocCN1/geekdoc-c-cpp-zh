
## Example: Complex Query That Combines Four Tables

Suppose you want to list the names of supervisors for the crew on the flight to Copenhagen on March 4, 2000. To solve this problem, you will need to use the following four tables.

| Table | Relevant Columns |
| :--- | :--- |
| Sasuser.Flightschedule identifies the crew who flew to Copenhagen on March 4, 2000 | EmpID, Date, Destination |
| Sasuser.Staffmaster identifies the names and states of residence for the employees | EmpID, FirstName, LastName, State |
| Sasuser.Payrollmaster identifies the job categories for the employees | EmpID, JobCode |
| Sasuser.Supervisors identifies the employees who are supervisors | EmpID, State, JobCategory |

Note: Supervisors live in the same state as the employees they supervise. There is one supervisor for each state and job category.

This problem can be handled in a number of different ways. Examine and compare three different techniques:

- Technique 1: using PROC SQL subqueries, joins, and in-line views
- Technique 2: using a multi-way join that combines four different tables and a reflexive join (joining a table with itself)
- Technique 3: using traditional SAS programming (a series of PROC SORT and DATA steps, followed by a PROC PRINT step)

## Example: Technique 1 (PROC SQL Subqueries, Joins, and In-Line Views)

### Overview

| Task | List the names of supervisors for the crew on the flight to Copenhagen on March 4, 2000. |
| :--- | :--- |
| Data | Sasuser.Flightschedule (EmpID, Date, Destination)<br>Sasuser.Staffmaster (EmpID, FirstName, LastName, State)<br>Sasuser.Payrollmaster (EmpID, JobCode)<br>Sasuser.Supervisors (EmpID, State, JobCategory) |

Note: Supervisors live in the same state as the employees they supervise. There is one supervisor for each state and job category.

Completing the stated task requires a complex query that includes several subqueries, joins, and an in-line view. To make the task more manageable, build the complex query piece-by-piece in four steps:

- 1. Identify the crew for the Copenhagen flight.
- 2. Find the states and job categories of the crew members that were returned by the first query.
- 3. Find the employee numbers of the crew supervisors, based on the states and job categories that were returned by the second query.
- 4. Find the names of the supervisors, based on the employee numbers that were returned by the third query.

Note that at each of the four steps, a new piece of the final query will be added. The final query will include the four separate pieces.

### Query 1: Identify the crew for the Copenhagen (CPH) flight

This query lists the employee ID numbers of all six crew members on the Copenhagen flight:

```
proc sql;
   select empid
   from sasuser.flightschedule
   where date='04mar2000'd
   and destination='CPH';
```

| EmpID |
|-------|
| 1556  |
| 1830  |
| 1124  |
| 1135  |
| 1437  |
| 1839  |

### Query 2: Find the states and job categories of the crew members

Query 1 becomes a subquery and returns the employee ID numbers of the six Copenhagen crew members to the outer query, Query 2. (Query 2 is shaded.) Query 2 uses an inner join to combine two tables. Query 2 selects the job category (by using the SUBSTR function to extract the job category from JobCode) and state for each of the six crew members.

```
proc sql;
select substr(JobCode,1,2) as JobCategory,
       state
from sasuser.staffmaster as s,
     sasuser.payrollmaster as p
where s.empid=p.empid and s.empid in
     (select empid
      from sasuser.flightschedule
      where date='04mar2000'd
      and destination='CPH');
```

| JobCategory | State |
|---|---|
| FA | CT |
| FA | NY |
| NA | NY |
| PT | NY |
| PT | CT |
| FA | NY |

### Query 3: Find the employee numbers of the crew supervisors

Query 2 becomes an in-line view within Query 3, and the alias c has been assigned to the in-line view. Query 2 returns to Query 3 the job category and state for each crew member. Query 3 selects the employee ID numbers for supervisors whose job category and state match the job category and state of a crew member.

Note: Sasuser.Supervisors specifies the label Supervisor ID for the EmpID column, and this label appears in the output.

```
proc sql;
select empid
from sasuser.supervisors as m,
     (select substr(JobCode,1,2) as JobCategory,
            state
      from sasuser.staffmaster as s,
           sasuser.payrollmaster as p
      where s.empid=p.empid and s.empid in
           (select empid
            from sasuser.flightschedule
            where date='04mar2000'd
            and destination='CPH')) as c
where m.jobcategory=c.jobcategory
  and m.state=c.state;
```

| Supervisor ID |
|---|
| 1431 |
| 1983 |
| 1352 |
| 1118 |
| 1106 |
| 1983 |

Note that two rows contain the same value of EmpID: 1983. This duplication indicates that two different crew members have the same manager. In all, there are five supervisors for the six crew members of the Copenhagen flight.

### Query 4: Find the names of the supervisors

Query 3 becomes a subquery within Query 4. Query 4 returns to Crew. Query 4 selects the names of the supervisors.

```
proc sql;
   select firstname, lastname
   from sasuser.staffmaster
   where empid in
   (select empid
    from sasuser.supervisors as m,
     (select substr(JobCode,1,2) as JobCategory,
            state
      from sasuser.staffmaster as s,
           sasuser.payrollmaster as p
      where s.empid=p.empid and s.empid in
           (select empid
            from sasuser.flightschedule
            where date='04mar2000'd
            and destination='CPH')) as c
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

- four SELECT statements
- four tables, each read separately.

This program is not optimized and, in addition, includes complex code that is likely to take a long time to write.

## Example: Technique 2 (PROC SQL Multi-way Join with Reflexive Join)

| Task | List the names of supervisors for the crew on the flight to Copenhagen on March 4, 2000. |
|---|---|
| Data | Sasuser.Flightschedule (EmpID, Date, Destination)<br>Sasuser.Staffmaster (EmpID, FirstName, LastName, State)<br>Sasuser.Payrollmaster (EmpID, JobCode)<br>Sasuser.Supervisors (EmpID, State, JobCategory) |

Note: Supervisors live in the same state as the employees they supervise. There is one supervisor for each state and job category.

You can also solve this problem by using a multi-way join with a reflexive join (joining a table to itself). The code is shown below:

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

## Example: Technique 3 (Traditional SAS Programming)

| Task | List the names of supervisors for the crew on the flight to Copenhagen on March 4, 2000. |
| :--- | :--- |
| Data | Sasuser.Flightschedule (EmpID, Date, Destination)<br>Sasuser.Staffmaster (EmpID, FirstName, LastName, State)<br>Sasuser.Payrollmaster (EmpID, JobCode)<br>Sasuser.Supervisors (EmpID, State, JobCategory) |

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

/* Find the State and job code for the crew. */
