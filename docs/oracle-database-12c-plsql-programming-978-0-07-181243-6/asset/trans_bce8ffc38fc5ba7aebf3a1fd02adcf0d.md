

在Introduction中有描述。第一步需要创建日志仓库，方法是创建以下表和序列：

```
SQL> CREATE TABLE price_event_log
  2  ( price_log_id   NUMBER
  3  , price_id       NUMBER
  4  , created_by     NUMBER
  5  , creation_date  DATE
  6  , last_updated_by NUMBER
  7  , last_updated_date DATE );
SQL> CREATE SEQUENCE price_event_log_s1;
```

触发器会将created_by和last_updated_by列作为应用程序"who_audit"信息的一部分来填充。它假设你正在剥离数据，这意味着你需要为会话设置client_info值。物理client_info部分位于V$SESSION视图中。你可以在本章后面的侧边栏"读取和写入会话元数据"中阅读更多相关概念。

```
EXECUTE dbms_application_info.set_client_info('3');
```

触发器依赖于CLIENT_INFO列的状态，但如你所料，它无法控制该列。因此，在执行期间如果CLIENT_INFO值缺失，触发器会赋值为-1。

以下定义了同时包含BEFORE EACH ROW和AFTER STATEMENT时机块的复合触发器：

```
SQL> CREATE OR REPLACE TRIGGER compound_price_update_t1
  2  FOR UPDATE ON price
  3  COMPOUND TRIGGER
  4  /* Declare a global record type. */
  5  TYPE price_record IS RECORD
  6  ( price_log_id    price_event_log.price_log_id%TYPE
  7  , price_id        price_event_log.price_id%TYPE
  8  , created_by      price_event_log.created_by%TYPE
  9  , creation_date   price_event_log.creation_date%TYPE
 10  , last_updated_by price_event_log.last_updated_by%TYPE
 11  , last_update_date price_event_log.last_update_date%TYPE );
 12  /* Declare a global collection type. */
 13  TYPE price_list IS TABLE OF PRICE_RECORD;
 14  /* Declare a global collection and initialize it. */
 15  price_updates   PRICE_LIST := price_list();
 16  BEFORE EACH ROW IS
 17  /* Declare local timing point variables. */
 18  c_user   NUMBER;
 19  c_user_id NUMBER;
 20  NVL(TO_NUMBER(SYS_CONTEXT('userenv','client_info')),-1);
 21  BEGIN
 22  /* Extend space and assign dynamic index value. */
 23  price_updates.EXTEND;
 24 c := price_updates.LAST;
 25 price_updates(c).price_log_id := price_event_log_s1.nextval;
 26 price_updates(c).price_id := :old.price_id;
 27 price_updates(c).created_by := user_id;
 28 price_updates(c).creation_date := SYSDATE;
 29 price_updates(c).last_updated_by := user_id;
 30 price_updates(c).last_update_date := SYSDATE;
 31 END BEFORE EACH ROW;
 32 AFTER STATEMENT IS
 33 BEGIN
 34 /* Bulk insert statement. */
 35 FORALL i IN price_updates.FIRST..price_updates.LAST
 36 INSERT INTO price_event_log
 37 VALUES
 38 ( price_updates(i).price_log_id
 39 , price_updates(i).price_id
 40 , price_updates(i).created_by
 41 , price_updates(i).creation_date
 42 , price_updates(i).last_updated_by
 43 , price_updates(i).last_update_date );
 44 END AFTER STATEMENT;
 45 END;
 46 /
```

BEFORE EACH ROW时机块收集行级数据并将其存储在全局集合中，随后可从另一个时机块读取。集合的数值索引是动态的，并利用Oracle集合API的LAST方法。如果你想了解其工作原理，请参阅第6章，其中有详细介绍。

AFTER STATEMENT时机块读取全局集合，并将数据批量插入到日志表中。下次触发器触发时，全局集合为空，因为集合触发器实现是序列化的。

你可以通过运行以下UPDATE语句来测试触发器：

```
SQL> UPDATE price
  2 SET last_updated_by =
  3 NVL(TO_NUMBER(SYS_CONTEXT('userenv','client_info')),-1);
```

然后，你可以查询price_event_log表：

```
SQL> SELECT * FROM price_event_log;
```

本示例向你展示了如何捕获行级数据，将其保存在全局集合中，并在语句级语句中重复使用。

本节解释了复合触发器，并向你展示了如何实现它们。它们允许你在单个触发器中混合语句级和行级触发器的优点与操作。

## 读取和写入会话元数据

向会话client_info列写入数据并从中读取数据的过程要求你使用dbms_application_info包。你使用dbms_application_info包中的set_client_info过程将数据写入V$SESSION视图中找到的64字符client_info列。以下匿名PL/SQL块假设created by和last_updated by列应为3：

```
SQL> BEGIN
  2   /* Write value to V$SESSION.CLIENT_INFO column. */
  3   DBMS_APPLICATION_INFO.SET_CLIENT_INFO('3');
  4   END;
  5   /
```

现在你可以通过调用read_client_info过程来读取此值。你应使用SQL*Plus启用SERVEROUTPUT，以便在运行以下程序时查看呈现的输出：

```
SQL> DECLARE
  2   client_info   VARCHAR2(64);
  3   BEGIN
  4   /* Read value from V$SESSION.CLIENT_INFO column. */
  5   DBMS_APPLICATION_INFO.READ_CLIENT_INFO(client_info);
  6   DBMS_OUTPUT.PUT_LINE(' || '||client_info||' || ');
  7   END;
  8   /
```

用户定义的会话列允许你存储与访问控制列表(ACL)中用户凭据相关的唯一信息。你在用户身份验证期间分配会话列值。随后，会话client_info列允许你在单个架构中管理多个用户交互。当经过身份验证的用户的会话client_info列值与表中的剥离列值匹配时，他们可以访问表中的行。

## 复习部分

本节描述了关于Oracle Database 12c复合数据库触发器架构的以下要点：

- 复合数据库触发器支持全局状态，允许你定义在四个时机点中任何一个都可用的变量。
- 复合数据库触发器支持四个时机点的DML事件：BEFORE STATEMENT、BEFORE EACH ROW、AFTER EACH ROW和AFTER STATEMENT。
- 复合数据库触发器不支持全局异常块，但每个时机块都支持异常块。

## INSTEAD OF触发器

你可以使用INSTEAD OF触发器来拦截INSERT、UPDATE和DELETE语句，并用替代的过程代码替换这些指令。非可更新视图通常具有INSTEAD OF触发器，以接受输出并解决导致视图不可更新的问题。从Oracle Database 11g Release 2开始，INSTEAD OF触发器支持版本化。

构建INSTEAD OF触发器的原型如下

```
CREATE [OR REPLACE] [EDITIONABLE | NONEDITIONABLE] TRIGGER trigger_name
INSTEAD OF {dml_statement}
ON {object_name | database | schema}
[FOR EACH ROW
[WHEN (logical_expression)]]
[DECLARE
declaration_statements
BEGIN
execution_statements
END [trigger_name];
/
```

INSTEAD OF触发器是强大的替代方案，用于解决如何使用复杂且不可更新的视图。当你了解SELECT语句的工作原理时，可以编写过程代码来更新通过不可更新视图无法直接访问的数据。

你只能针对视图部署INSTEAD OF DML触发器。视图是否可更新没有限制，但通常INSTEAD OF触发器是为不可更新视图构建的。

以下视图由出版社网站提供的数据模型支持。它也是一个不可更新视图，因为DECODE语句，如下所示：

```
SQL> CREATE OR REPLACE VIEW account_list AS
2   SELECT c.member_id
3         , c.contact_id
4         , m.account_number
5         , c.first_name
6         || DECODE(c.middle_name,NULL,'',' '||c.middle_name||' ')
7         || c.last_name FULL_NAME
8   FROM contact c JOIN member m ON c.member_id = m.member_id;
```

如果没有INSTEAD OF触发器，针对此视图的DML语句可能会引发ORA-01776异常，指出不允许通过连接修改多个基表。

你也可能引发ORA-01779异常，指出不允许修改某列，因为它无法映射到非键保留表。

你可以创建一个INSTEAD OF触发器，允许你从此视图更新或删除数据。然而，该视图没有足够的信息来支持向任一基表执行INSERT语句。在不重新定义视图的情况下，也没有以编程方式修复这些缺陷的方法。

