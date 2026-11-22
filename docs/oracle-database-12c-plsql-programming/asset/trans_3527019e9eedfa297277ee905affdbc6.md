

这里我有三个变量：一个全局包变量，G_VARIABLE；一个过程的形式参数，P_VARIABLE；以及一个局部变量，L_VARIABLE。我以变量所在的作用域来命名我的变量。所有全局变量都以 G_ 开头，参数以 P_ 开头，局部变量以 L_ 开头。这样做的主要原因是区分 PL/SQL 变量和数据库表中的列。例如，像下面这样的过程将始终打印 EMP 表中 ENAME 不为 null 的每一行：

```
create procedure p (ENAME in varchar2 )
begin
  for x in ( select * from emp where ename = ENAME ) loop
    Dbms_output.put_line ( x.empno );
  end loop;
end;
```

SQL 看到 ename = ENAME，并将 ENAME 列与其自身进行比较（当然）。我们可以使用 ename = P.ENAME；也就是说，用过程名限定对 PL/SQL 变量的引用，但这太容易忘记，从而导致错误。

我总是以作用域来命名我的变量。这样，我可以轻松地区分参数、局部变量和全局变量，同时消除列名和变量名之间的任何歧义。

