

```
9 BEGIN
10 INSERT INTO connection_log
11 (event_user_name, event_type, event_date)
12 VALUES (user_name, 'DISCONNECT', SYSDATE);
13 END disconnecting;
14 END user_connection;
15 /
```

你可能会注意到 connection_log 表有四个列，但 INSERT 语句只使用了三个。之所以可能，是因为 connection_log_t1 触发器会自动从 connection_log_s1 序列中分配下一个值。你可以在本章的“行级触发器”部分找到 connection_log_t1 触发器的源代码。本节已演示了如何构建系统触发器。

## 复习部分

本节已介绍有关 Oracle Database 12c 系统和数据库事件触发器的以下要点：

- 系统和数据库事件触发器允许你捕获诸如登录或退出系统、或连接到不同架构等事件。
- 系统和数据库事件触发器最适合用于记录活动，而非引发异常。

## 触发器限制

在 Oracle Database 12c 中实现触发器存在多项限制。这些限制在不同版本之间基本一致，但从 Oracle Database 11g 开始，已放宽部分变异表限制。前面章节已介绍仅适用于一种触发器类型的限制。

以下小节介绍其余限制。

### 最大触发器大小

触发器主体长度不得超过 32,760 字节，如本章开头“触发器简介”部分所述。此大小限制意味着你应考虑保持触发器主体较小。你可以通过将编码逻辑移至其他架构级组件（如函数、过程和包）来实现此目的，而不会丢失任何实用性。将编码逻辑移出触发器主体的一个优势是，你可以重用代码。你还可以封装架构级对象，但无法封装触发器主体。附录 F 讨论了如何封装 PL/SQL 代码以防止他人窥视。

### SQL 语句

非系统触发器主体不能包含 DDL 语句。它们也不能包含数据控制语言（DCL）或事务控制语言（TCL）命令，如 ROLLBACK、SAVEPOINT 或 COMMIT。当触发器在触发语句的范围内运行时，此规则同样适用于你从非系统触发器主体中调用的架构级组件。

如果将触发器声明为自治触发器，非系统触发器主体可以包含 DCL 命令，因为它们不会更改事务范围。它们在事务范围之外运行。你可以通过在触发器的 DECLARE 块中放置以下内容，使触发器在触发语句范围之外工作：

```
PRAGMA AUTONOMOUS_TRANSACTION;
```

与远程事务相关的 SQL 语句存在更大问题。如果你从触发器主体中调用远程架构级函数或过程，可能会遇到时间戳或签名不匹配。不匹配会使触发器失效，并导致触发的 SQL 语句失败。

### LONG 和 LONG RAW 数据类型

LONG 和 LONG RAW 数据类型是旧版组件。无人致力于更新它们，你应尽早迁移到 LOB。

你不能在触发器中使用 LONG 或 LONG RAW 数据类型声明局部变量。但是，当值可以转换为受约束的数据类型（如 CHAR 或 VARCHAR2）时，可以向 LONG 或 LONG RAW 列插入值。最大长度为 32,000 字节。

当列声明为 LONG 或 LONG RAW 数据类型时，行级触发器不能使用 :new 或 :old 伪记录或数据行。

### 变异表

变异表是正在发生变化的表。变化可能来自 INSERT、UPDATE 或 DELETE 语句，或来自 DELETE CASCADE 约束。此类错误仅可能发生在行级触发器上。

当表正在变化时，你无法查询或修改表。仔细想想这很合理。如果触发器因表上的更改而触发，它在更改最终确定之前无法看到该更改。虽然你可以访问新旧伪记录，但无法读取表的状态。任何此类尝试都会引发 ORA-04091 异常。

以下示例演示了如何发生变异错误。首先创建变异表，如下所示：

```
SQL> CREATE TABLE mutant
2   ( mutant_id   NUMBER
3   , mutant_name VARCHAR2(20) );
```

然后可以插入四只主要的忍者神龟：

```
SQL> INSERT INTO mutant VALUES (mutant_s1.nextval,'Donatello');
SQL> INSERT INTO mutant VALUES (mutant_s1.nextval,'Leonardo');
SQL> INSERT INTO mutant VALUES (mutant_s1.nextval,'Michelangelo');
SQL> INSERT INTO mutant VALUES (mutant_s1.nextval,'Raphael');
```

插入数据后，可以构建以下触发器：

```
SQL> CREATE OR REPLACE TRIGGER mutator
2   AFTER DELETE ON mutant
3   FOR EACH ROW
4   DECLARE
5    lv_rows NUMBER;
6   BEGIN
7 SELECT COUNT(*)
8 INTO lv_rows
9 FROM mutant;
10 dbms_output.put_line(' lv_rows has '||lv_rows||' ');
11 END;
12 /
```

触发器主体尝试获取行数，但由于记录集尚未最终确定，无法找到行数。此限制旨在防止触发器看到不一致的数据。

你可以通过运行以下命令从 mutant 表中删除 Michelangelo 来触发触发器：

```
SQL> DELETE FROM mutant
2 WHERE mutant_name = 'Michelangelo';
```

运行该语句后，DELETE 语句引发以下错误堆栈：

```
DELETE FROM mutant WHERE mutant_name = 'Michelangelo'
*
ERROR at line 1:
ORA-04091: table PLSQL.MUTANT is mutating, trigger/function may not see it
ORA-06512: at "PLSQL.MUTATOR", line 4
ORA-04088: error during execution of trigger 'PLSQL.MUTATOR'
```

当触发器遇到变异表时，它会回滚触发器主体指令和触发语句。既然你了解变异错误发生的原因，就应小心避免此类错误。

### 系统触发器

系统触发器可能会带来有趣的问题。大多数问题与事件属性函数施加的限制或约束有关。某些事件属性函数对于特定 DDL 事件可能未定义。你应参考本章前面的“事件属性函数”部分，以准确了解事件属性函数的预期行为。

事件属性函数在 Oracle 标准包中声明和实现。系统触发器编译失败后，你还可能会在创建对象时遇到问题。这发生在 CREATE 事件触发器中：当 CREATE 事件触发触发器，且触发器主体因缺少对象依赖而无效时。缺少的依赖会使触发器失效并将其标记为无效。当你尝试创建缺失的对象时，CREATE 事件触发器会引发 ORA-04098 错误并禁止 DDL 语句。要继续，你必须删除无效触发器，修复对象依赖，并重新编译触发器。

你可以使用在“数据定义语言触发器”部分中创建的 audit_creation 触发器来说明此限制。如果删除 audit_creation 表，audit_creation 触发器将变为无效。随后，在尝试创建此缺失表时，你会引发 ORA-04098 错误。在删除或禁用触发器之前，你无法继续。你可以通过运行以下命令禁用触发器：

```
ALTER TRIGGER audit_creations DISABLE;
```

现在你可以创建表，触发器在被调用时应重新验证。如果触发器仍然无效，可以使用以下语法对其进行编译：

```
ALTER TRIGGER audit_new_stuff COMPILE;
```

本节已介绍一些触发器限制。你应查看各个部分，了解特定于某些触发器类型的限制。

## 复习部分

本节已介绍有关 Oracle Database 12c 触发器限制的以下要点：

- 触发器主体长度不得超过 32,760 字节，即 LONG 数据类型的大小。
- LONG 和 LONG RAW 数据类型是旧版组件，你应避免使用它们实现解决方案。
- 变异表是正在发生变化的表，在表变化期间无法查询或修改数据。
- 当系统触发器编译失败时，你可能会遇到 DDL 语句的问题。

## 支持脚本

本节介绍放置在 McGraw-Hill Professional 网站上的程序，用于支持本章。

- ddl_triggers.sql 程序包含支持 DDL 触发器示例的脚本。
- dml_triggers.sql 程序包含支持 DML 触发器示例的脚本。
- compound_triggers.sql 程序包含支持复合触发器示例的脚本。
- system_triggers.sql 程序包含支持系统和数据库事件触发器示例的脚本。

## 摘要

本章回顾了五种数据库触发器类型，并解释了触发器及其架构。

## 掌握度检查

掌握度检查是一系列判断题和选择题，可让你确认自己对本章内容的理解程度。你可以查看附录 I 以获取这些问题的答案。

