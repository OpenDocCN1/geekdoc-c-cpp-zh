

## .nextval 的向后兼容性

在早期版本中，例如 Oracle Database 10g，您需要从 INSERT 语句中删除对 .nextval 伪列的调用。对于较旧的版本，您需要像这样重构它：

```
SQL> CREATE OR REPLACE TRIGGER price_t
  2   AFTER UPDATE OF price_type ON price
  3   DECLARE
  4    lv_price_id NUMBER;
  5   BEGIN
  6   -- Retrieve sequence value and store in local variable.
  7    SELECT price_type_log_s1.nextval
  8    INTO lv_price_id
  9   FROM dual;
 10  -- Insert logging values.
 11   INSERT INTO price_type_log
 12   VALUES
 13   ( lv_price_id
 14   , USER
 15   , SYSDATE);
 16   END price_t;
 17  /
```

这种重构要求您在第 4 行声明一个局部变量，然后在第 7 到 8 行从序列中选择一个值，并在第 13 行的 INSERT 语句中使用该局部变量。相对而言，向后移动需要做大量工作，但这可能就是 Oracle 在当前版本中使其在 DML 语句内部工作的原因。

Oracle Database 11g 及更高版本确实支持在 PL/SQL 块内的 SQL 语句中引用序列 .nextval 和 .currval 伪列。包含以下内容：

![](img/c6a9fe25b56d6a929c5823c3d9577ddc_551_0.png)

```
SQL> CREATE OR REPLACE TRIGGER price_t1
  2   AFTER UPDATE OF price_type ON price
  3   BEGIN
  4   /* This statement only works in Oracle 11g forward. */
  5   INSERT INTO price_type_log
  6   VALUES
  7   (price_log_s1.nextval,USER,SYSDATE);
  8   END price_t1;
  9   /
```

可以合理地假设，代码将在一段时间内继续在 SQL 语句和事务管理中使用 .nextval 和 .currval 伪列。但是，您应该考虑迁移到新的标识列，这些标识列在附录 B 的“标识列”部分中讨论。

假设您使用 price_id 标识列重新定义 price 表，则触发器将更改为 INSERT 语句的以下重写签名：

```
SQL> CREATE OR REPLACE TRIGGER price_t1
  2   AFTER UPDATE OF price_type ON price
  3   BEGIN
  4   /* This statement only works in Oracle 11g forward. */
  5   INSERT INTO price_type_log
  6   (user_id, action_date)
  7   VALUES
  8   (USER, SYSDATE);
  9   END price_t1;
 10  /
```

第 6 行提供了一个重写签名。重写签名限定您将在 VALUES 子句中提供哪些列的数据。您可以查看附录 B 的“插入语句”部分，以了解有关 INSERT 语句的更多详细信息。就我个人而言，我认为这样代码更简洁，并且它当然更易于移植到其他关系数据库。

您可以通过运行以下 UPDATE 语句来触发此操作，该语句不会更改任何内容，因为它只是将 price_type 列的当前值重新分配给其自身：

```
SQL> UPDATE price p
  2   SET p.price_type = p.price_type
  3   WHERE EXISTS (SELECT NULL
  4   FROM price q
  5   WHERE q.price_id = p.price_id);
```

以下查询显示触发器已触发并将审核信息写入 price_type_log 表：

```
SQL> SELECT *
  2   FROM price_type_log;
```

本小节向您展示了如何使用语句级 DML 触发器。下一节将向您展示如何编写行级触发器。

## 行级触发器

行级触发器让您能够捕获每行的新值和旧值。这些信息可以让您审核更改、分析行为，并在不执行数据库恢复操作的情况下恢复旧数据。

在行级触发器中使用 FOR EACH ROW 子句时，有两个伪记录。它们都引用 DML 语句中引用的列。伪记录是复合变量；new 或 old 是 WHEN 子句中的伪记录变量名，:new 和 :old 是触发器中的绑定变量。它们之所以不同，是因为触发器声明和主体是独立的 PL/SQL 块。new 和 old 伪记录由行级触发器声明在作用域中声明。触发器声明是调用块，触发器主体是被调用块。当数据库会话中的事件触发触发器时，绑定变量在 PL/SQL 块之间按引用传递。伪记录的元素是伪字段。

new 和 old 伪记录是会话级复合变量。它们在触发事件（即 DML 语句）的作用域中隐式声明。与独立函数和过程不同，触发器没有正式签名，但它们可以访问 DML 语句更改的列值。这些列值是伪记录的元素，即伪字段。伪字段值是 INSERT 语句插入的列、UPDATE 语句设置的列或 DELETE 语句销毁的列。

您通过在 WHEN 子句中引用 new 或 old 伪记录、组件选择器和列名来访问伪字段。在触发器主体内，您在伪记录前加上冒号 (:)。冒号允许您在触发器主体中引用外部作用域的伪记录。DML 语句声明列名列表（*伪字段*）。

以下示例演示了一个触发器，该触发器将姓氏中的空格替换为连字符，用于带连字符的姓名。实际上，在一些人力资源部门中，这是一条业务规则，不允许 last_name 列中包含多个姓名。这种做法一直让我觉得奇怪，因为有许多姓名以 de 或 von 等前缀开头，后面跟着一个空格。

```
CREATE OR REPLACE TRIGGER contact_insert_t1
BEFORE INSERT ON contact
FOR EACH ROW
WHEN (REGEXP_LIKE(:new.last_name, ' '))
BEGIN
:new.last_name := REGEXP_REPLACE(:new.last_name, ' ', '-', 1, 1);
END contact_insert_t1;
/
```

WHEN 子句检查 contact 表中 last_name 列的伪字段值是否包含空格。如果满足条件，触发器将控制权传递给触发器主体。触发器主体有一条语句：REGEXP_REPLACE 函数将伪字段的副本作为实际参数；REGEXP_REPLACE 将字符串中的任何空格更改为连字符，并将修改后的值作为结果返回。结果被赋给伪字段，并成为 INSERT 语句中的值。这是使用 DML 触发器强制执行所有姓氏都以连字符形式输入的业务策略的示例。

该触发器取决于您是否已运行 create_store.sql 脚本，如本书简介中所述。在测试架构中编译触发器后，您可以通过运行以下 INSERT 语句来测试触发器：

```
SQL> INSERT INTO contact
  2   ( contact_id
  3   , last_update_date )
  4   VALUES
  5   ( contact_s1.nextval
  6   , 'Catherine'
  7   , 'Zeta Jones'
  8   , SYSDATE );
```

它将姓氏转换为带连字符的姓氏。您可以从 contact 表中查询 last_name 以查看实际插入的值：

```
SQL> SELECT last_name
  2  FROM contact
  3  WHERE last_name LIKE 'Zeta%';
```

您应该得到以下结果：

| 姓氏 |
|-----------|
| Zeta-Jones |

让我们在同一表上添加另一个触发器，并指示它跟随 contact_insert_t1 触发器的执行。此触发器的代码检查 first_name 列中的多个姓名，并仅接受第一个：

```
SQL> CREATE OR REPLACE TRIGGER contact_insert_t2
  2  BEFORE INSERT ON contact
  3  FOR EACH ROW
  4  FOLLOWS contact_insert_t1
  5  WHEN (REGEXP_LIKE(:new.first_name, ' '))
  6  BEGIN
  7  /* Accept only the first of multiple names. */
  8  :new.first_name :=
  9  SUBSTR(:new.first_name,1,REGEXP_INSTR(:new.first_name, ' ',1,1,0,'i')-1);
 10  END contact_insert_t2;
 11  /
```

您应该注意 _t1 后缀表示第一个触发器，第二个触发器使用 _t2 后缀是因为它应该跟随第一个触发器。第 4 行说明它是第二个触发器，因为它跟随没有 FOLLOWS 子句的触发器。第 8 行和第 9 行解析作为 first_name 列插入的值，并仅插入第一个子字符串。

一个新的 INSERT 语句让我们可以同时测试两个触发器。它插入符合两个触发器 WHEN 子句条件的 first_name 和 last_name 值。这意味着触发器会触发并运行各自的触发器主体。

INSERT 语句如下

```
SQL> INSERT INTO contact
  2  ( contact_id,
  3  ...
  4  last_update_date )
  5  VALUES
  6  ( contact_s1.nextval
  7  ...
  8  'John the Actor'
  9  ,'Rhys Davies'
  10  ...
  11  , SYSDATE );
```

