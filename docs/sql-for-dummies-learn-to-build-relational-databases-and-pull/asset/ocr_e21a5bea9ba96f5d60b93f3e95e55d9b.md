![](bbox=[0.08, 0.11, 0.22, 0.18])

I haven't specified a primary key yet, because that is a little more involved when you're dealing with temporal data. I deal with that later in this chapter.

For now, put some data into this table and see what it looks like:

```
```sql
INSERT INTO employee_aptp
VALUES (12345, DATE '2011-01-01', DATE '9999-12-31',
'Sales');
```
```

The resulting table has one row, as shown in Table 7-1.

| EmpID | EmpStart | EmpEnd | EmpDept |
|---|---|---|---|
| 12345 | 2011-01-01 | 9999-12-31 | Sales |

The end date of 9999-12-31 indicates that this employee's tenure with the company has not ended yet. For simplicity, I have left off the hours, minutes, seconds, and fractional seconds in this and subsequent examples.

Now suppose that on March 15, 2012, employee 12345 is temporarily assigned to the Engineering department until July 15, 2012, returning to the Sales department thereafter. You can accomplish this with the following UPDATE statement:

```
```sql
UPDATE employee_aptp
FOR PORTION OF EmpPeriod
FROM DATE '2012-03-15'
TO DATE '2012-07-15'
SET EmpDept = 'Engineering'
WHERE EmpID = 12345;
```
```

After the update, the table now has three rows, as shown in Table 7-2.

| EmpID | EmpStart | EmpEnd | EmpDept |
|---|---|---|---|
| 12345 | 2011-01-01 | 2012-03-15 | Sales |
| 12345 | 2012-03-15 | 2012-07-15 | Engineering |
| 12345 | 2012-07-15 | 9999-12-31 | Sales |