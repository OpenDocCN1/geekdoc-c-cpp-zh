There are many reasons why you would want to use a function-based index, with the following chief among them:

+   - They are easy to implement and provide immediate value.
+   - They can be used to speed up existing applications without changing any of their logic or queries.

The following subsections provide relevant cases of implementing function-based indexes.

# A Simple Function-Based Index Example

Consider the following example. We want to perform a case-insensitive search on the ENAME column of the EMP table. Prior to function-based indexes, we would have approached this in a very different manner. We would have added an extra column to the EMP table called UPPER_ENAME, for example. This column would have been maintained by a database trigger on INSERT and UPDATE; that trigger would simply have set NEW.UPPER_NAME := UPPER(:NEW.ENAME). This extra column would have been indexed. Now with function-based indexes, we remove the need for the extra column.

We begin by creating a copy of the demo EMP table in the SCOTT schema and adding some data to it:

```
EODA0R0A12CR1> create table emp
2  as
3  select *
4  from scott.emp
5  where i=0;
Table created.
EODA0R0A12CR1> insert into emp
2  (empno,ename,job,mgr,hiredate,sal,comm,deptno)
3  select rownum eno,
4  initcap(substr(object_name,1,10)) ename,
5  substr(object_type,1,9) 10b,
6  rownum MGR,
7  created hiredate,
8  rownum SAL,
9  rownum COMM,
10 (mod(rownum,4)+1)*10 DEPTNO
11 from all_objects
12 where rownum < 10000;
9999 rows created.
```

Next, we will create an index on the UPPER value of the ENAME column, effectively creating a case-insensitive index:

```
EODA0R0A12CR1> create index emp_upper_idx on emp(upper(ename));
Index created.
```

Finally, we'll analyze the table since, as noted previously, we need to make use of the CBO to use function-based indexes. As of Oracle 10g, this step is technically unnecessary; as the CBO is used by default and dynamic sampling would gather the needed information, but gathering statistics is a more correct approach.