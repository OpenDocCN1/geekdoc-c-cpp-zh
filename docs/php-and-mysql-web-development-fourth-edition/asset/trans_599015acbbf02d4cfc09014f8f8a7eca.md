

| 理查德·M. | 尼克松 | 1913-01-09 | 1994-04-22 |
| 杰拉尔德·R. | 福特 | 1913-07-14 | 2006-12-26 |

在此示例中，过程体执行一条 `SELECT` 语句。如示例所示，该语句的结果集不会作为过程值返回，而是发送到客户端。过程可以生成多个结果集，每个结果集依次发送到客户端。

迄今所示的示例仅查询了信息，但存储例程也可以修改表，如下一个示例所示。`update_expiration()` 是一个用于更新数据的存储例程。它接受历史联盟成员的 ID，并使用给定的过期日期更新相应的成员行：

```
CREATE PROCEDURE update_expiration (p_id INT UNSIGNED, p_date DATE)
BEGIN
  UPDATE member SET expiration = p_date WHERE member_id = p_id;
END;
```

以下对 `update_expiration()` 的调用将会员过期日期设置为当前日期的一年后，以及“终身会员”（`NULL` 表示“无过期”）：

```
mysql> CALL update_expiration(61, CURDATE() + INTERVAL 1 YEAR);
mysql> CALL update_expiration(87, NULL);
```

存储函数受到限制，即它们不能修改由调用该函数的语句正在读取或写入的表。存储过程通常不受此限制，但如果从存储函数中调用，则也会受到此限制。例如，你不能在用于从 `member` 表中选择数据的语句中使用的存储函数内部调用 `update_expiration()`。

## 4.2.1 存储函数和过程的权限

存储函数和过程属于某个数据库。要创建存储函数或过程，必须拥有该数据库的 `CREATE ROUTINE` 权限。默认情况下，创建存储例程时，如果你尚未拥有 `EXECUTE` 和 `ALTER ROUTINE` 权限，服务器会自动授予你这两项权限，以便你可以执行该例程或将其删除。如果你删除了例程，服务器也会自动撤销这些权限。如果你不希望发生自动权限授予和撤销，可以将 `automatic_sp_privileges` 系统变量设置为 0。

如果服务器启用了二进制日志，存储函数将受到额外条件的约束，这些条件旨在通过限制创建非确定性或修改数据的函数，使二进制日志适用于备份和复制。（如果函数对给定输入值产生不同的结果，则通过重新执行二进制日志恢复数据可能无法恢复原始数据，并且该函数在主服务器和从服务器上的复制行为可能不同。）这些条件如下：

- 如果未启用 `log_bin_trust_function_creators` 系统变量，则必须拥有 `SUPER` 权限才能创建存储函数。此外，你创建的每个函数都应是确定性的且不应修改数据。为表明这一点，请使用 `DETERMINISTIC`、`NO SQL` 或 `READS SQL DATA` 特性之一进行声明。例如：

```
CREATE FUNCTION half (p_value DOUBLE)
RETURNS DOUBLE
DETERMINISTIC
BEGIN
RETURN p_value / 2;
END;
```

- 如果启用了 `log_bin_trust_function_creators` 系统变量，则不强制执行任何限制。这最适用于可以信任 MySQL 服务器的所有用户不会定义不安全存储函数的情况。

与 `log_bin_trust_function_creators` 相关的条件也适用于触发器创建。在 MySQL 5.1.6 之前，你不太可能注意到这一点，因为创建触发器必须拥有 `SUPER` 权限，而 `SUPER` 会覆盖 `log_bin_trust_function_creators` 限制。

## 4.2.2 存储过程参数类型

存储过程可以有三种参数类型之一。对于 IN 参数，调用者将值传入过程。该值可以在过程内部修改，但过程返回后，调用者不可见任何更改。OUT 参数则相反。过程为参数赋值，调用者在过程返回后可以访问该值。INOUT 参数允许调用者传入一个值，并获取返回的值。

要显式指定参数类型，请在参数列表中将 IN、OUT 或 INOUT 紧跟在参数名称之前使用。如果未给出类型，参数默认为 IN。

要使用 OUT 或 INOUT 参数，请在调用过程时指定变量名。过程可以设置参数值，过程返回后，相应变量将具有该值。当你需要计算产生多个结果值时，OUT 和 INOUT 参数类型尤其有用。（存储函数仅返回单个值，因此不适用于此类情况。）

以下演示了如何使用 OUT 参数。它统计 student 表中男生和女生的数量，并通过参数返回计数，以便调用者可以访问：

```
CREATE PROCEDURE count_students_by_sex (OUT p_male INT, OUT p_female INT)
BEGIN
  SELECT COUNT(*) FROM student WHERE sex = 'M' INTO p_male;
  SELECT COUNT(*) FROM student WHERE sex = 'F' INTO p_female;
END;
```

要调用该过程，请为参数提供用户定义的变量。过程将计数放入这些参数中，过程返回后，变量包含计数。

```
mysql> CALL count_students_by_sex(@mcount, @fcount);
mysql> SELECT 'Number of male students: ', @mcount;
+-------------------------+----------+
| Number of male students: | @mcount  |
+-------------------------+----------+
| Number of male students: | 16       |
+-------------------------+----------+
mysql> SELECT 'Number of female students:', @fcount;
+--------------------------+----------+
| Number of female students: | @fcount  |
+--------------------------+----------+
| Number of female students: | 15       |
+--------------------------+----------+
```

更复杂的示例可能需要额外的参数。例如，你可以编写一个过程，该过程具有一个 IN 参数，用于指示 score 表中测试或小测验的 ID。该过程可以从相关分数计算描述性统计量（均值、标准差、范围等），然后通过 OUT 参数将所有这些值传回给调用者。

IN、OUT 和 INOUT 关键字不适用于存储函数、触发器或事件。对于存储函数，所有参数都类似于 IN 参数。触发器和事件根本没有参数。

## 4.3 触发器

触发器是与特定表关联的存储程序，定义为针对该表的 INSERT、DELETE 或 UPDATE 语句激活。触发器可以设置为在语句处理的每一行之前或之后激活。触发器定义包括触发器激活时执行的语句。

以下列表描述了触发器提供的一些优势：

- 触发器可以检查或更改要插入或用于更新行的新数据值。这使你可以强制执行数据完整性约束，例如验证百分比是否为 0 到 100 之间的值。它还使执行输入数据过滤成为可能。

- 触发器可以根据表达式为列提供默认值。这使你可以绕过列定义中的默认值必须是常数的限制。

- 触发器可以在行被删除或更新之前检查其当前内容。例如，可以利用此功能对现有行的更改进行日志记录。

要创建触发器，请使用 CREATE TRIGGER 语句。定义指示触发器激活的特定语句类型（INSERT、UPDATE 或 DELETE），以及它是在行修改之前还是之后激活。触发器创建的基本语法如下：

```
CREATE TRIGGER trigger_name    # the trigger name
{BEFORE | AFTER}               # when the trigger activates
{INSERT | UPDATE | DELETE}     # what statement activates it
ON tbl_name                    # the associated table
FOR EACH ROW trigger_stmt;     # what the trigger does
```

`tbl_name` 是触发器关联的表；`trigger_name` 是触发器本身的名称。就触发器命名而言，我喜欢采用一种约定，以帮助明确触发器的目的和表关联，例如，对于 `tbl_name` 上的 BEFORE INSERT 或 AFTER INSERT 触发器，使用 `bi_tbl_name` 或 `ai_tbl_name`。

`trigger_stmt` 是触发器主体，即触发器激活时执行的语句。在触发器主体中，可以使用语法 `NEW.col_name` 来引用 INSERT 或 UPDATE 触发器中要插入或更新的新行中的列。同样，可以使用 `OLD.col_name` 来引用 DELETE 或 UPDATE 触发器中要删除或更新的旧行中的列。要在 BEFORE 触发器中在值存储到表之前更改列值，请使用 `SET NEW.col_name = value`。

以下示例显示了一个名为 `bi_t` 的触发器，用于表 `t` 的 INSERT 语句，该表具有一个用于存储百分比值（0 到 100）的整数 percent 列和一个 DATETIME 列。触发器使用 BEFORE，以便在将数据值插入表之前对其进行检查。

```
mysql> CREATE TABLE t (percent INT, dt DATETIME);
mysql> delimiter $
mysql> CREATE TRIGGER bi_t BEFORE INSERT ON t
    -> FOR EACH ROW BEGIN
    ->   SET NEW.dt = CURRENT_TIMESTAMP;
    ->   IF NEW.percent < 0 THEN
    ->     SET NEW.percent = 0;
    ->   ELSEIF NEW.percent > 100 THEN
    ->     SET NEW.percent = 100;
    ->   END IF;
    -> END$
mysql> delimiter ;
```

触发器执行两个操作：

  - 对于尝试插入不在 0 到 100 范围内的百分比值，触发器会将该值转换为最近的端点。

