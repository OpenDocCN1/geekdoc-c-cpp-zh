

## Oracle 唯一索引

您可以在 Oracle 数据库中将索引作为独立对象创建。索引的行为与约束不同。例如，在数据库目录的 USER_CONSTRAINTS 管理视图或 ALL_ 和 DBA_CONSTRAINTS 超级用户视图中，均不可见 UNIQUE 约束。但是，您可以在 ALL_INDEXES、DBA_INDEXES、USER_INDEXES 或 USER_IND_COLUMNS 视图中找到唯一索引的条目。

以下查询与查找 UNIQUE 约束的查询类似，但使用了不同的表。它查找所有唯一索引。

```
COLUMN table_owner FORMAT A10
COLUMN index_name FORMAT A20
COLUMN table_name FORMAT A20
COLUMN column_position FORMAT 9
COLUMN column_name FORMAT A20
SQL> SELECT ui.table_owner
  2 , ui.index_name
  3 , ui.uniqueness
  4 , ui.table_name
  5 , ui.column_position
  6 , ui.column_name
  7 FROM user_indexes ui JOIN user_ind_columns uic
  8 ON ui.index_name = uic.index_name
  9 AND ui.table_name = uic.table_name
 10 WHERE ui.uniqueness = 'UNIQUE';
```

若要查找非唯一索引，只需将第 10 行更改如下：

```
10 WHERE ui.uniqueness = 'NONUNIQUE';
```

您还可以在不修改索引所组织的表的情况下删除（或移除）索引。之所以可行，是因为没有 UNIQUE 约束依赖于唯一索引。

需要注意的是，唯一约束会创建唯一索引，且每个索引都会加快访问速度，同时减慢插入、更新和删除操作。应为自然键以及代理键与自然键的组合添加唯一约束。除自然键用途外使用唯一约束需要谨慎考虑，因为这可能会影响吞吐量效率，尤其是在在线事务处理（OLTP）系统中。

## 主键约束

如前所述，主键唯一标识表中的每一行。主键也是表的公开标识符。因此，主键是一个表中的数据与其他表中的数据之间的联系点。主键还包含外键列复制和保存的值。在使用参照完整性时，主键和外键的共享值允许您通过连接操作将不同表中的数据关联在一起。

主键可以是列约束或表约束。当它们应用于单个列（例如代理键）时，是列约束；当它们应用于自然键时，通常是表约束，因为自然键通常包含多个列。自然键通常包含多个列，因为这通常是您在集合中确定唯一性的方式。

单列主键表现出两种行为：它是 *非空*，且是 *唯一*。多列主键可以具有与单列主键不同的一组行为。尽管列集合在集合中必须为非空且唯一，但一个或多个（而非全部）列可能包含空值。此规则在行业关系型数据库中 *不* 一致地强制执行。

Oracle 将所有主键实现为 NOT NULL 和 UNIQUE。这意味着单列或多列主键中的所有列都是 *强制* 列。任何尝试在主键列中插入空值的操作都会生成 ORA-01400 错误。错误消息会告知您，无法将 NULL 插入主键。

您可以为主键约束指定有意义的名称，但如果不指定，Oracle 会分配系统生成的名称。如果不为主键约束指定有意义的名称，回溯主键约束错误会困难得多。您可以在 CDB_DBA_ALL_ 或 USER_CONSTRAINTS 和 USER_CONS_COLUMNS 管理视图中查找主键的定义。主键在 CONSTRAINT_TYPE 列中始终具有 P。

此查询的语法如下：

```
SQL> COLUMN owner      FORMAT A10 HEADING "Owner"
SQL> COLUMN table_name FORMAT A20 HEADING "Table Name"
SQL> COLUMN constraint_name FORMAT A20 HEADING "Constraint Name"
SQL> COLUMN column_name FORMAT A20 HEADING "Column Name"
SQL> COLUMN constraint_type FORMAT A1 HEADING "Primary|Key"
SQL> SELECT   ucc.owner,
2             , ucc.constraint_name
3             , ucc.table_name
4             , ucc.position
5             , ucc.column_name
6   FROM      user_constraints uc INNER JOIN user_cons_columns ucc
7             ON   uc.owner = ucc.owner
8             AND  uc.constraint_name = ucc.constraint_name
9             WHERE uc.constraint_type = 'P';
```

创建表时绝不应省略主键约束。同样，您应创建包含代理主键列和所有自然键列的唯一约束。唯一约束加速所有连接解析，因为它依赖于多个列而非单个列。

## 外键约束

如图 A-4 所示，外键约束既是列级约束，也是外部约束。列级约束将值列表限制为主键列或列集合中存在的值。主键列通常存在于另一个表中，这就是外部约束存在的原因。当外键指向同一表中的主键时，会发生自引用关系。在自引用关系中，主键和外键是不同的列或不同的列集合。

外键约束基本上指示数据库仅允许将列的值插入或更新为引用主键中存在的值。外键始终包含与主键相同数量的列，且所有列的数据类型必须匹配。

列和数据类型匹配条件是最小匹配条件。外键列中的值必须与主键列中的值匹配。多或少，外键对外键列施加了一个值的边界范围。

外键和主键列中的匹配值允许您将一个表中找到的行与另一个表中找到的行进行连接。主键和外键之间的连接基于列值的相等性，它们是等值连接，即基于两个列或两个列集合中值的相等性的连接。

外键约束使数据库负责强制执行交叉引用规则。这些规则确保参照完整性，这意味着约束引用保证外键值必须存在于有效主键值列表中。许多商业数据库应用程序不通过约束强制执行参照完整性，因为公司选择通过存储程序来强制执行。保护关系完整性的存储程序集合是应用程序编程接口（API）。API 的好处在于它消除了外键约束带来的开销。这也意味着在没有数据库级约束验证的情况下，DML 语句运行速度更快。

外键约束的缺点虽然微小，但很重要，需要理解。虽然外键约束保证了数据的参照完整性，但代价是性能下降。外键的一个不错的折中做法是在阶段环境（预生产环境）中部署它们，以识别 API 中的任何参照完整性问题。

**注意**
阶段环境是稳定的信息技术公司进行最终用户测试和最终集成测试的地方。

无论是否部署以维护参照完整性，外键约束都是电子数据处理（EDP）审计员的有用工具。例如，EDP 审计员可以尝试添加外键约束，以验证 API 是否确实维护了关系的完整性。如果无法添加外键，EDP 审计员就知道 API 存在问题。当数据不满足必要的参照完整性规则时，就会发生这种故障。同样，当可以将外键约束添加到主键到外键关系时，EDP 审计员会验证 API 的参照完整性。此类实验性外键约束在 EDP 审计结束时会被移除。

Oracle 外键约束非常强大，可能有三种实现方式：

- 默认实现会在外键持有该值副本时，阻止对主键值的更新或删除。
- 另一种实现允许您删除行，但不允许更新主键列或列集合的值。这是通过在创建或修改外键约束时追加 ON DELETE CASCADE 子句来实现的。

## 强制或可选外键

一些数据库开发人员存在一种错误的观念，即认为外键约束限制了列的基数，使其必须具有值。外键约束并未实现 NOT NULL 约束。当您希望防止在没有有效外键值的情况下插入或更新行时，必须指定 NOT NULL 约束。

