

7 BEGIN
8   OPEN c;
9   FETCH c INTO characterset;
10 CLOSE c;
11 RETURN characterset;
12 END character_set;
13 /

你将此函数的执行权限授予需要访问数据库字符集的架构。以下语句将该权限授予 PLSQL 架构：

```
SQL> GRANT EXECUTE ON character_set TO plsql;
```

向目标架构授予权限后，你应连接到 PLSQL 架构并创建指向 system.CHARACTER_SET 函数的同义词或别名。使用以下语法：

```
CREATE SYNONYM character_set FOR system.character_set;
```

这使得本地架构可以将表示字符集的字符串作为表达式返回。这种方法正是让你能够在多字节字符集中更新 BLOB 列的方式。它消除了那个讨厌的 ORA-21560 错误，因为 LENGTH 函数返回的是字符集所需的字节数，而非原始存储大小。正确使用此函数，你可以处理二进制流的实际长度。你也可以使用 DUMP 函数来查找字节流的实际长度。

## EMPTY_CLOB 函数

EMPTY_CLOB 函数的工作方式与 EMPTY_BLOB 函数类似。它允许你使用空 CLOB 数据类型初始化数据库列。这很重要，因为大对象有三种可能的状态：null、空或已填充。当你尝试操作 null CLOB 列时，dbms_lob 包会引发 ORA-22275 异常而失败。引发该错误是因为列中未找到 null 值的有效定位符。

当存在空 CLOB 时，dbms_lob 包会引发 ORA-01403 异常而失败。这比在列未初始化时收到的“invalid LOB locator”消息更有意义，而且你始终可以向空 CLOB 列追加数据。在某些情况下，在表创建期间使用默认值可能是一个可行的解决方案，但通常有充分的理由在想要使用 CLOB 列之前将其保留为 null。

下一个程序假设你已创建以下表：

```
SQL> CREATE TABLE sample (sample_id NUMBER, sample_clob CLOB);
```

然后向表中插入如下记录：

```
SQL> INSERT INTO sample (sample_id) VALUES (1);
```

以下演示如何更新现有行中的 CLOB 列：

```
SQL> DECLARE
 2   amount BINARY_INTEGER := 100;
 3   buffer VARCHAR2(2000) := 'Something is better than nothing.';
 4   offset INTEGER := 1;
 5   source CLOB;
 6
 7  BEGIN
 8   UPDATE sample
 9   SET sample_clob = empty_clob()
10   WHERE sample_id = 1
11   RETURNING sample_clob INTO source;
12  -- Check that the source is empty.
13  IF NVL(dbms_lob.getlength(source),0) = 0 THEN
14   dbms_lob.writeappend(source,LENGTH(buffer),buffer);
15  END IF;
16  -- Read the first 2,000 characters of the CLOB.
17  dbms_lob.read(source,amount,offset,buffer);
18  dbms_output.put_line (buffer);
19  END;
20 /
```

本节演示了如何在 UPDATE 语句中使用 EMPTY_CLOB 函数。你也可以以同样的方式在 INSERT 语句的 VALUES 子句中使用它，或在创建表或修改表以包含 CLOB 列时将其作为默认列值使用。

> 注意
> 当 WRITEAPPEND 过程的第二个实际参数为 null 值或 0 时，会引发 ORA-21560 异常。

## GREATEST 函数

GREATEST 函数允许你检查两个值中哪个最大。这适用于标量数据类型，如日期、数字和字符串。原型是

```
GREATEST(variable1, variable2)
```

GREATEST 函数要求两个实际参数具有相同的数据类型，并返回该数据类型中的最大值。比较波士顿红袜队和纽约洋基队在 2007 赛季的获胜场次显示，96 场胜利为波士顿红袜队赢得了分区冠军。

```
SQL> BEGIN
 2   dbms_output.put_line(GREATEST(96,94));
 3  END;
 4 /
```

或者，你可以比较两个日期，例如 Sammy Sosa 击出第 600 个职业本垒打的日期与 Alexander Rodriguez 击出第 500 个职业本垒打的日期。以下程序使用 TO_CHAR 函数演示返回类型实际上是日期，因此可以对其应用格式掩码：

```
rodriguez DATE := '04-AUG-07';
sosa DATE := '20-JUN-07';
BEGIN
dbms_output.put_line(
TO_CHAR(GREATEST(rodriguez,sosa),'Mon DD, YYYY'));
END;
/
```

这将打印较晚的日期：

Aug 04, 2007

尽管前面的示例较小，但字符串比较突出了使用 GREATEST 函数作为实现传统降序冒泡排序的关键元素。作为按引用传递的过程，局部交换过程非常简单，在程序成功完成后会使数组重新排序。

冒泡排序使用一组嵌套循环，让你将第一个元素与集合中的所有元素进行比较，将最大元素放在第一位——或按降序排列：

```
TYPE namelist IS TABLE OF VARCHAR2(12);
names NAMELIST := namelist('Bonds','Aaron','Ruth','Mays');
-- Local swap procedure.
PROCEDURE swap (a IN OUT VARCHAR2, b IN OUT VARCHAR2) IS
c VARCHAR2(12);
BEGIN
c := b;
b := a;
a := c;
END swap;
BEGIN
FOR i IN 1..names.COUNT LOOP
FOR j IN 1..names.COUNT LOOP
IF names(i) = GREATEST(names(i),names(j)) THEN
swap(names(i),names(j));
END IF;
END LOOP;
END LOOP;
FOR i IN 1..names.COUNT LOOP
dbms_output.put_line(names(i));
END LOOP;
END;
/
```

该示例打印职业本垒打王前四名的按降序排列的姓氏：

- Ruth
- Mays
- Bonds
- Aaron

你也可以通过将 GREATEST 比较替换为以下行来实现相同的排序：

```
IF names(i) < names(j) THEN
```

进行比较时，你确实需要注意 Unicode 和不同字符集的行为。CONVERT 函数可以帮助你确保比较是在相同字符集之间进行。

这些示例已演示了 GREATEST 函数的多功能性。它们将在 LEAST 函数的描述中重新讨论。

## LEAST 函数

LEAST 函数允许你检查两个值中哪个最小。这适用于标量数据类型，如日期、数字和字符串。原型是

```
LEAST(variable1, variable2)
```

LEAST 函数要求两个实际参数具有相同的数据类型，并返回该数据类型中的最小值。比较波士顿红袜队和纽约洋基队在 2007 赛季的获胜场次显示，94 场胜利输掉了分区冠军，归纽约洋基队所有：

```
SQL> BEGIN
2    dbms_output.put_line(LEAST(96,94));
3  END;
4  /
```

或者，你可以比较两个日期，例如 Sammy Sosa 击出第 600 个职业本垒打的日期与 Alexander Rodriguez 击出第 500 个职业本垒打的日期。以下程序使用 TO_CHAR 函数演示返回类型实际上是日期，因此可以对其应用格式掩码：

```
SQL> DECLARE
2    rodriguez DATE := '04-AUG-07';
3    sosa      DATE := '20-JUN-07';
4
5  BEGIN
6    dbms_output.put_line(
7      TO_CHAR(LEAST(rodriguez,sosa),'Mon DD, YYYY'));
8  END;
9  /
```

这将打印较早的日期：

Jun 20, 2007

尽管前面的示例较小，但字符串比较突出了使用 LEAST 函数作为实现传统冒泡排序的关键元素。作为按引用传递的过程，局部交换过程非常简单，在程序成功完成后会使数组重新排序。

冒泡排序使用一组嵌套循环，让你将第一个元素与集合中的所有元素进行比较，将最小元素放在第一位——或按字母升序排列：

```
SQL> DECLARE
  2  TYPE namelist IS TABLE OF VARCHAR2(12);
  3  names NAMELIST := namelist('Sarah', 'Joseph', 'Elise', 'Ian', 'Ariel'
  4                         , 'Callie', 'Nathan', 'Spencer', 'Christienne');
  5  -- Local swap procedure
  6  PROCEDURE swap (a IN OUT VARCHAR2, b IN OUT VARCHAR2) IS
  7    c VARCHAR2(12);
  8  BEGIN
  9    c := b;
 10    b := a;
 11    a := c;
 12  END swap;
 13  BEGIN
 14    FOR i IN 1 .. names.COUNT LOOP
 15      FOR j IN 1 .. names.COUNT LOOP
 16        IF names (i) = LEAST (names (i), names (j)) THEN
 17          swap (names (i), names (j));
 18        END IF;
 19      END LOOP;
 20    END LOOP;
 21    FOR i IN 1 .. names.COUNT LOOP
 22      dbms_output.put_line(names(i));
 23    END LOOP;
 24  END;
 25  /
```

这将集合中的名称重新排序为字母升序列表：

- Ariel
- Callie
- Christianne
- Elise
- Ian
- Joseph
- Nathan
- Sarah
- Spencer

你也可以通过将 LEAST 比较替换为以下行来实现相同的排序：

```
IF names(i) < names(j) THEN
```

进行比较时，你确实需要注意 Unicode 和不同字符集的行为。CONVERT 函数可以帮助你确保比较是在相同字符集之间进行。

这些示例已演示了 LEAST 函数的多功能性。它们将在 GREATEST 函数的描述中重新讨论。

