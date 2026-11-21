```
var emps = from emp in db.employees
where emp.Location == "Redmond"
select emp;
```