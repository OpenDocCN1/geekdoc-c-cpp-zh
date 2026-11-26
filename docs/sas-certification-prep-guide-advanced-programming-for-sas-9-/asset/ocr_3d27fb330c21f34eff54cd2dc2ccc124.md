```
end;
quit;
```

# Updating Rows in a Table by Using a CASE Expression (Alternate Syntax)

```
proc sql outobs=10;
   select lastname, firstname, jobcode,
      case substr(jobcode,3,1)
         when '1' then 'junior'
         when '2' then 'intermediate'
         when '3' then 'senior'
         else 'none'
      end as Joblevel
   from sasuser.payrollmaster,
      sasuser.staffmaster
   where staffmaster.empid=
      payrollmaster.empid;
quit;
```

# Deleting Rows in a Table

```
proc sql;
   delete from work.frequentflyers2
   where pointsearned-pointsused<=0;
quit;
```

# Adding, Modifying, and Dropping Columns in a Table

```
proc sql;
   alter table work.payrollmaster4
      add Age num
      modify dateofhire date format=mmddyy10.
      drop dateofbirth, gender;
quit;
```

# Dropping a Table

```
proc sql;
   drop table work.payrollmaster4;
quit;
```

# Points to Remember

+   * The CREATE TABLE statement generates only a table as output, not a report.
+   * The UPDATE statement does not insert new rows into a table. To insert rows, you must use the INSERT statement.