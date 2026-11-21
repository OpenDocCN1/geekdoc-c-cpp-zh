```
var emps = from emp in db.employees
where (emp => emp.Location == "Redmond")
select (emp => emp);
```