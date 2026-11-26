Here is the query output.

| Avg Salary |
|------------|
| 54079.62   |

# Using a Summary Function with Columns Outside of the Function

Suppose you calculate an average for each job group and group the results by job code. Your first step is to add an existing column (JobCode) to the SELECT clause list. The modified query is shown here:

```
proc sql outobs=20;
select Jobcode, avg(salary) as AvgSalary
from sasuser.payrollmaster;
```

Consider what the query output looks like now that the SELECT statement contains a column (JobCode) that is not a summary function argument.