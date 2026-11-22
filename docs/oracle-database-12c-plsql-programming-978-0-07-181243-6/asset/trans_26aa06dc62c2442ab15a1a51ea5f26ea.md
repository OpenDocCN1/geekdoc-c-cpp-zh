

行级触发器 connection_log_t1 演示了为 Oracle Database 10g 编写伪自动编号触发器的正确方法（随着 Oracle 12c 的发布而过时）：

```
SQL> CREATE OR REPLACE TRIGGER connection_log_t1
2 BEFORE INSERT ON connection_log
3 FOR EACH ROW
4 BEGIN
5 SELECT connection_log_s1.nextval
6 INTO :new.event_id
7 FROM dual;
8 END;
9 /
```

connection_log_t1 触发器演示了管理序列，但也向你展示了如何将伪字段变量 SELECT INTO。当在 Oracle Database 12c 数据库上部署时，你真的应该修改触发器，因为你不再需要从伪表 dual 中将序列值选择到变量中。你可以直接赋值。

行级触发器 connection_log_t2 演示了为 Oracle Database 12c 编写伪自动编号触发器的正确方法：

```
SQL> CREATE OR REPLACE TRIGGER connection_log_t2
2 BEFORE INSERT ON connection_log
3 FOR EACH ROW
4 BEGIN
5 :new.event_id := connection_log_s1.nextval;
6 END;
7 /
```

connection_log_t1 和 connection_log_t2 触发器始终触发，这意味着即使在你不希望它们触发时也会触发。你将失去覆盖基于序列的列值的能力。

这些行级触发器说明了两个处理规则。一条规则是，你必须在 WHEN 子句中将伪记录行作为普通变量引用，因为实际触发器在与 DML 事务相同的内存范围内触发。另一条规则是，你必须在实际触发器范围内将伪行列作为绑定变量引用，它在不同的内存空间中运行。伪行 new 和 old 是按引用传递的结构，当到达触发器体时，它们包含你活动 DML 会话变量的值。new 和 old 伪记录变量在返回到活动 DML 会话时，还会接收触发器体中所做的任何更改。

当执行 INSERT 语句时，所有 old 伪记录列都为 null；当运行 DELETE 语句时，new 伪记录列为 null。在 UPDATE 语句期间，new 和 old 伪记录都存在，但仅限于 SET 子句引用的列。表 12-2 显示了伪记录的可用性。

本小节已向你展示如何编写行级触发器。它演示了如何在 WHEN 子句和触发器体中使用 new 和 old 伪记录。

| | old | new |
|---|---|---|
| INSERT | 否 | 是 |
| UPDATE | 是 | 是 |
| DELETE | 是 | 否 |

表 12-2. 伪记录可用性

本节已介绍如何使用 DML 触发器，并考察了语句级和行级触发器的实现。你应该能够根据本节所学内容使用 DML 触发器。

## 复习部分

本节已描述有关 Oracle Database 12c DML 数据库触发器架构的以下要点：

- DML 触发器可以在 INSERT、UPDATE 或 DELETE 语句之前或之后触发。
- DML 触发器可以是语句级或行级触发器。
- DML 触发器可以在与 INSERT、UPDATE 或 DELETE 语句相同的事务范围内运行，也可以在自治范围内运行。
- 你可以通过提供 INSERT 或 UPDATE 数据库触发器来支持 MERGE 语句。
- 语句级 DML 触发器在 INSERT、UPDATE 或 DELETE 语句之前和之后各触发一次。
- 行级 DML 触发器可以传递任何 INSERT、UPDATE 或 DELETE 语句的记录结构，这使你能够评估和更改 old 和 new 列值。
- WHEN 子句允许你过滤触发器触发其触发器体的时间。
- 你可以从 Oracle Database 11g 开始使用 FOLLOWS 子句对数据库触发器进行排序。
- Oracle Database 11g 及更高版本支持数据库触发器的版本化。
- 你可以使用 DML 触发器在代理键列中模拟自动编号。方法是将序列调用到会话内存中，然后使用序列的下一个值作为主键值。
- 单个 DML 触发器可以管理 INSERT、UPDATE 或 DELETE 事件，也可以同时管理两个或多个事件。

## 复合触发器

复合触发器在向表中插入、更新或删除数据时，既充当语句级触发器，也充当行级触发器。如前所述，复合触发器包含全局触发器状态和四个时序块。你可以使用复合触发器在四个时序点捕获信息：(a) 触发语句之前，(b) 触发语句的每个行更改之前，(c) 触发语句的每个行更改之后，(d) 触发语句之后。当你需要在语句级和行级事件两个层面采取行动时，可以使用这类触发器在值更改之前对其进行审计、检查、保存和替换。

在复合触发器出现之前，你必须不遗余力地模拟这种行为，并且在 `AFTER STATEMENT` 触发器失败时存在内存泄漏的风险。复合触发器的工作方式类似于多线程进程。触发器整体有一个声明部分，每个 *时序点部分* 都有自己的局部声明部分。时序点部分是复合触发器的从属触发器块。

当你希望同时获得语句级和行级触发器的行为时，可以使用复合触发器。复合触发器可以定义在表或视图上。复合触发器不支持使用 `WHEN` 子句过滤操作或使用自治事务 `PRAGMA`。你可以在更新中将 `UPDATE OF column_name` 筛选器用作控制事件。此外，复合触发器的触发顺序不保证，因为它们可能与独立触发器的触发交错（*混合在一起*）。

![](img/c6a9fe25b56d6a929c5823c3d9577ddc_561_0.png)

**提示**

你始终可以调用自治运行的存储函数或过程。

复合触发器不支持 `EXCEPTION` 块，但你可以在任何从属时序点块中实现 `EXCEPTION` 块。`GOTO` 命令仅限于单个时序点块，这意味着你不能在时序块之间调用。你可以在行级语句块中使用 `:new` 和 `:old` 伪记录，但不能在其他地方使用。

复合触发器的最小实现要求你至少实现一个时序点块。只有 DML 语句会触发复合触发器。此外，当 (a) DML 语句未更改任何行且 (b) 触发器未实现至少一个 `BEFORE STATEMENT` 或 `AFTER STATEMENT` 块时，复合触发器不会触发。当 DML 语句使用批量操作时，复合触发器具有显著的性能优势。

复合触发器的原型是

```
CREATE [ OR REPLACE ] [EDITIONABLE | NONEDITIONABLE] TRIGGER trigger_name
FOR {INSERT | UPDATE | UPDATE OF column [, column [, ...] ] | DELETE}
ON table_name
COMPOUND TRIGGER
[BEFORE STATEMENT IS
[declaration_statement]
BEGIN
execution_statement
END BEFORE STATEMENT;]
[BEFORE EACH ROW IS
[declaration_statement]
BEGIN
    execution_statement
END BEFORE EACH ROW;}
[AFTER EACH ROW IS
    [declaration_statement]
    BEGIN
        execution_statement
    END AFTER EACH ROW;}
[AFTER STATEMENT IS
    BEGIN
        execution_statement
    END AFTER STATEMENT;]
END / [(trigger_name);]
/
```

以下示例将前一节“行级触发器”中的插入事件行级触发器重写为复合触发器。

```
SQL> CREATE OR REPLACE TRIGGER compound_connection_log_t1
  2   FOR INSERT ON connection_log
  3   COMPOUND TRIGGER
  4

  5   BEFORE EACH ROW IS
  6   BEGIN IF :new.event_id IS NULL THEN
  7       :new.event_id := connection_log_s1.nextval;
  8   END IF;
  9   END BEFORE EACH ROW;
 10
 11   END;
/
```

关于复合触发器，你应注意三个关键要素。

- 你不能使用 WHEN 子句过滤此类触发器中的事件。
- 如前所述，:new 和 :old 伪记录仅在 BEFORE EACH ROW 和 AFTER EACH ROW 时序块中可用。
- 在全局声明块中声明的变量在已实现的所有时序块执行期间保留其值。

你可以在 BEFORE EACH ROW 时序点或 AFTER EACH ROW 时序点收集行级信息，并将该信息转移到触发器体中声明的全局集合。然后，你可以在 AFTER STATEMENT 时序点使用集合内容执行批量操作。如果不将数据写入另一个表，可能会引发“最大递归调用数”错误，ORA-00036。

下一个示例演示了在行级时序点收集信息，将其转移到全局集合，并在 AFTER STATEMENT 时序块中将其作为批量事务处理。此示例取决于你运行 create_store.sql 脚本，

