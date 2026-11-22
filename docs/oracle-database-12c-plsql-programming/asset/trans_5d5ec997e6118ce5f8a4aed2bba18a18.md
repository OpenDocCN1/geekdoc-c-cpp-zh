

| 部门编号 | 部门名称 | 员工编号 | 员工姓名 | 职位 | 经理编号 | 雇佣日期 | 薪水 | 佣金 |
|---|---|---|---|---|---|---|---|---|
| 10 | 会计部 | 7782 | CLARK | 经理 | 7839 | 09-JUN-81 | 2450 | |
| 10 | 会计部 | 7839 | KING | 总裁 | | 17-NOV-81 | 5000 | |
| 10 | 会计部 | 7934 | MILLER | 文员 | 7782 | 23-JAN-82 | 1300 | |
| 20 | 研究部 | 7369 | SMITH | 文员 | 7902 | 17-DEC-80 | 800 | |
| 20 | 研究部 | 7566 | JONES | 经理 | 7839 | 02-APR-81 | 2975 | |
| 20 | 研究部 | 7788 | SCOTT | 分析师 | 7566 | 09-DEC-82 | 3000 | |
| 20 | 研究部 | 7876 | ADAMS | 文员 | 7788 | 12-JAN-83 | 1100 | |
| 20 | 研究部 | 7902 | FORD | 分析师 | 7566 | 03-DEC-81 | 3000 | |
| 30 | 销售部 | 7499 | ALLEN | 销售员 | 7698 | 20-FEB-81 | 1600 | 300 |
| 30 | 销售部 | 7521 | WARD | 销售员 | 7698 | 22-FEB-81 | 1250 | 500 |
| 30 | 销售部 | 7654 | MARTIN | 销售员 | 7698 | 28-SEP-81 | 1250 | 1400 |
| 30 | 销售部 | 7698 | BLAKE | 经理 | 7839 | 01-MAY-81 | 2850 | |
| 30 | 销售部 | 7844 | TURNER | 销售员 | 7698 | 08-SEP-81 | 1500 | 0 |
| 30 | 销售部 | 7900 | JAMES | 文员 | 7698 | 03-DEC-81 | 950 | |

已选中 14 行。

我们可以将 EMPS 列强制转换为表，它自然为我们完成了连接——不需要连接条件。事实上，由于我们的 EMP 类型没有 DEPTNO 列，表面上没有可连接的内容。Oracle 为我们处理了这种细微差别。

那么，我们如何更新数据呢？假设我们想给 10 号部门发放 100 美元的奖金。我们会编写如下代码：

```
EODA@ORA12CR1> update
  2   table( select emps
  3     from dept_and_emp
  4     where deptno = 10
  5   )
  6   set comm = 100
  7   /
3 rows updated.
```

这里就是“每行一个虚拟表”概念发挥作用的地方。在前面显示的 SELECT 谓词中，可能不明显每行都有一个表，尤其是因为没有连接等操作；它看起来有点像魔法。然而，UPDATE 语句表明每行都有一个表。我们选取了一个离散的表进行 UPDATE——这个表没有名称，只有一个用于标识它的查询。如果我们使用的查询没有 SELECT 恰好一个表，我们将收到以下内容：

```
EODA@ORA12CR1> update
  2   table( select emps
  3     from dept_and_emp
  4     where deptno = 1
  5   )
  6   set comm = 100
  7   /
*
ERROR at line 1:
ORA-22908: reference to NULL table value
```

```
EODA@ORA12CR1> update
  2  table( select emps
  3          from dept_and_emp
  4          where deptno > 1
  5        )
  6  set comm = 100
  7  /
table( select emps
       *
ERROR at line 2:
ORA-01427: single-row subquery returns more than one row
```

如果返回少于一行（一个嵌套表实例），更新将失败。通常更新零行是可以的，但在这种情况下不是——它会返回错误，就像在常规表更新中省略了表名一样。如果返回多于一行（多个嵌套表实例），更新将失败。通常更新多行是完全可以的。这表明 Oracle 认为 DEPT_AND_EMP 表中的每一行都指向另一个表，而不仅仅是关系模型中的另一组行。

这是嵌套表与父子关系表之间的语义差异。在嵌套表模型中，每个父行对应一个表。在关系模型中，每个父行对应一组行。这种差异有时会使嵌套表的使用有些麻烦。考虑我们正在使用的这个模型，它提供了一种从单个部门角度跟踪数据的非常整洁的方法。如果我们想提出诸如“King 为多少名员工工作？”“我们有多少个部门为我们工作？”之类的问题，这是一个糟糕的模型。这些问题最好针对 EMP 关系表来提出；在这个嵌套表模型中，我们只能通过 DEPT 数据访问 EMP 数据。我们必须始终进行连接；无法单独查询 EMP 数据。嗯，我们无法以受支持且有文档的方法来做，但可以使用一个技巧（关于这个技巧稍后详述）。如果我们需要更新 EMPS_NT 中的每一行，就必须执行四次更新：针对 DEPT_AND_EMP 中的每一行各执行一次，以更新与每个行关联的虚拟表。

还需要考虑的一点是，当我们更新 10 号部门的员工数据时，从语义上讲我们正在更新 DEPT_AND_EMP 表中的 EMPS 列。我们理解物理上涉及两个表，但从语义上讲只有一个。尽管我们没有更新 DEPT 表中的任何数据，但包含我们修改的嵌套表的行会被锁定，其他会话无法更新。在传统的父子表关系中，情况并非如此。

这就是我倾向于避免将嵌套表用作持久存储机制的原因。*很少有*子表不是单独查询的。在前面的示例中，EMP 表应该是一个强实体。它独立存在，因此需要单独查询。我发现几乎总是如此。我倾向于通过关系表上的视图来使用嵌套表。

现在我们已经了解了如何更新嵌套表实例，插入和删除就非常简单了。让我们向 10 号部门的嵌套表实例添加一行，并从 20 号部门删除一行：

```
EODA@ORA12CR1> insert into table
  2  ( select emps from dept_and_emp where deptno = 10 )
  3  values
  4  ( 1234, 'NewEmp', 'CLERK', 7782, sysdate, 1200, null );
1 row created.
```

```
EODA@ORA12CR1> delete from table
  2  ( select emps from dept_and_emp where deptno = 20 )
  3  where ename = 'SCOTT';
1 row deleted.
```

```
EODA@ORA12CR1> select d.dname, e.empno, ename, deptno
2   from dept_and_emp d, table(d.emps) e
3  where d.deptno in ( 10, 20 );
```

| 部门名称 | 员工编号 | 员工姓名 | 部门编号 |
|---|---|---|---|
| 会计部 | 7782 | CLARK | 10 |
| 会计部 | 7839 | KING | 10 |
| 会计部 | 7934 | MILLER | 10 |
| 会计部 | 1234 | NewEmp | 10 |
| 研究部 | 7369 | SMITH | 20 |
| 研究部 | 7566 | JONES | 20 |
| 研究部 | 7876 | ADAMS | 20 |
| 研究部 | 7902 | FORD | 20 |

已选中 8 行。

这就是查询和修改嵌套表的基本语法。你会发现，你经常需要像我们刚才做的那样对这些表进行去嵌套，尤其是在查询中，以便使用它们。一旦你在概念上可视化“每行一个虚拟表”概念，使用嵌套表就会容易得多。

我之前说过，“我们必须始终连接；无法单独查询 EMP 数据”，但随后我加了一个 caveat：“如果你真的需要，可以。”这部分文档不详细，仅将此方法作为最后的手段使用。它在你需要批量更新嵌套表时最为有用（记住，你需要通过带连接的 DEPT 表来完成）。有一个文档不足的 hint（它被简要提及，但未完全记录），即 NESTED_TABLE_GET_REFS，各种工具（包括已弃用的 EXP 和 IMP 实用程序）使用它来处理嵌套表。这也是了解嵌套表物理结构的一种方式。如果你使用这个 hint，可以查询得到一些“神奇”的结果。以下查询是 EXP（数据卸载实用程序）用于从此嵌套表提取数据的查询：

```
EODA@ORA12CR1> SELECT /*+NESTED_TABLE_GET_REFS+*/
2  NESTED_TABLE_ID, SYS_NC_ROWINFO$ FROM "EODA"."EMPS_NT";
```

```
NESTED_TABLE_ID SYS_NC_ROWINFO$(EMPNO, ENAME, JOB, MGR, HIREDATE,
EF6CDA23E23D315AE0A43B7D040FA0A620 EMP_TYPE(7782, 'CLARK', 'MANAGER', 7839, '09-JUN-81', 2450, 100)
EF6CDA23E23D315AE0A43B7D040FA0A620 EMP_TYPE(7839, 'KING', 'PRESIDENT', NULL, '17-NOV-81', 5000, 100)
...
```

嗯，这有点令人惊讶，如果你描述这个表：

```
EODA@ORA12CR1> desc emps_nt
```

| 名称 | 空？ | 类型 |
|---|---|---|
| EMPNO | | NUMBER(4) |
| ENAME | | VARCHAR2(10) |
| JOB | | VARCHAR2(9) |
| MGR | | NUMBER(4) |
| HIREDATE | | DATE |
| SAL | | NUMBER(7,2) |
| COMM | | NUMBER(7,2) |

这两列甚至都不显示。它们是嵌套表隐藏实现的一部分。NESTED_TABLE_ID 实际上是指向父表 DEPT_AND_EMP 的外键。DEPT_AND_EMP 实际上有一个隐藏列，用于连接到 EMPS_NT。SYS_NC_ROWINFO$ 列是一个魔法列；它更像是一个函数，而不是列。这里的嵌套表实际上是一个对象表（由对象类型组成），SYS_NC_ROWINFO$ 是 Oracle 内部引用行作为对象的方式，而不是引用每个标量列。在底层，Oracle 为我们所做的就是使用系统生成的主键和外键实现父子表。如果我们再深入一点，可以查询真正的数据字典，查看 DEPT_AND_EMP 表中的所有列：

```
EODA@ORA12CR1> select name
  2 from sys.col$
  3 where obj# = ( select object_id
  4 from dba_objects
  5 where object_name = 'DEPT_AND_EMP'
  6 and owner = 'EODA' )
  7 /
```

| 名称 |
|---|
| DEPTNO |
| DNAME |
| EMPS |
| LOC |
| SYS_NC0000400005$ |

从嵌套表中选择此列，我们会看到类似这样的内容：

```
EODA@ORA12CR1> select SYS_NC0000400005$ from dept_and_emp;
```

```
SYS_NC0000400005$
EFGCDA2E3E2D315AE0A4B7D04F0AA620
EFGCDA2E3E2D315AE0A4B7D04F0AA620
EFGCDA2E3E2F315AE0A4B7D04F0AA620
EFGCDA2E3E30315AE0A4B7D04F0AA620
```

这个看起来很奇怪的列名 SYS_NC0000400005$ 是放入 DEPT_AND_EMP 表中的系统生成键。如果我们再深入一点，会发现 Oracle 在此列上放置了一个唯一索引。然而，不幸的是，它没有为 EMPS_NT 中的 NESTED_TABLE_ID 建立索引。这个列确实需要索引，因为我们总是从 DEPT_AND_EMP 连接到 EMPS_NT。如果你像刚才那样使用所有默认设置来使用嵌套表，这是一个需要记住的重要事项：始终为嵌套表中的 NESTED_TABLE_ID 建立索引！

不过，在这一点上我已经跑题了——我之前在谈论如何将嵌套表当作真实表来处理。NESTED_TABLE_GET_REFS hint 为我们做到了这一点。我们可以这样使用这个 hint：

```
EODA@ORA12CR1> select /*+ nested_table_get_refs */ ename  /* empno, ename
  2 from emps_nt where ename like 'AXX';
```

| 员工编号 | 员工姓名 |
|---|---|
| 7782 | CLARK |
| 7876 | ADAMS |
| 7499 | ALLEN |
| 7521 | WARD |

