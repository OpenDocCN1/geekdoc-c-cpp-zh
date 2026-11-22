

你在两种情况下将唯一约束定义为列外约束。第一种情况是当你已应用非空列内约束并希望创建唯一单列约束时。第二种情况是当你希望创建多列唯一约束时。

单列唯一约束的语法如下：

```
, UNIQUE (common_lookup_id)
```

唯一约束的多列语法差别不大。唯一的区别是使用逗号分隔的列名列表来代替单个列。此语法示例包含用户定义的约束名称：

```
, CONSTRAINT un_lookup UNIQUE (common_lookup_table, common_lookup_column, common_lookup_type)
```

最常用的表级约束是外键约束。在列外约束中，你必须提供 FOREIGN KEY 短语，这与以 REFERENCES 关键字开头的列内版本不同。以下是一个没有用户定义约束名称的 FOREIGN KEY 约束示例：

```
, FOREIGN KEY (system_id) REFERENCES common_lookup (common_lookup_id)
```

system_id 列名标识表中受 FOREIGN KEY 约束的列。REFERENCES 子句标识括号内约束用于查找主键值列表的表和列。在命名 FOREIGN KEY 约束时，你会添加 CONSTRAINT 关键字和用户定义的约束名称。语法如下：

```
, CONSTRAINT fk_system_01 FOREIGN KEY (system_id) REFERENCES common_lookup (common_lookup_id)
```

与唯一约束类似，你可以提供单列引用或逗号分隔的列列表。单列 FOREIGN KEY 约束通常引用由序列生成的代理键。多列 FOREIGN KEY 值与表的多列（或复合）自然键相关。复合主键具有主键约束，并且还具有隐式创建的唯一约束。

这就介绍了如何在 CREATE TABLE 语句语法中定义约束。你还可以使用 ALTER TABLE 语句添加、删除、禁用或启用约束。本附录稍后的“添加、修改和删除列”部分介绍了如何使用 ALTER TABLE 语句。下一节将向你展示创建分区表的语法。

## 索引

索引是独立的数据结构，用于查找数据的替代路径。它们可以且通常会加快查询和其他 DML 命令（如 INSERT、UPDATE、MERGE 和 DELETE 语句）的处理速度。索引也称为快速访问路径。

Oracle Database 12c 数据库在创建索引后会维护其完整性。

索引的优点是它们可以提高 SQL 语句性能。缺点是它们会对每个 INSERT、UPDATE、MERGE 和 DELETE 语句造成开销，因为数据库会通过为索引支持的表中每个相关更改插入、更新或删除项来维护它们。

索引具有两个关键属性——可用性和可见性。默认情况下，索引既可用又可见。这意味着它们对 Oracle Database 12c 基于成本的优化器可见，并且在针对其支持的表运行语句时可用。

你可以将任何索引设为不可见，在这种情况下，查询和 DML 语句不会使用该索引，因为它们看不到它。但是，基于成本的优化器仍然可以看到该索引，并会随任何 DML 语句更改对其进行维护。这意味着将索引设为不可见并不完全等同于使索引不可用或暂时删除它。不可见索引会变成开销，因此通常是一种短期解决方案，用于运行在没有索引时表现更好的资源密集型语句，同时避免在语句运行后重建索引的成本。

你还可以将索引设为不可用，在这种情况下，它将停止收集信息并变得过时，数据库会删除其索引段。当你将其更改回可用索引时，需要重建索引。

索引基于键的原理工作。键通常是一组列或表达式，你可以在其上构建索引，但键也可能是单个列。基于一组列的索引是复合索引（或称串联索引）。

索引可以是唯一索引或非唯一索引。每当你通过分配主键或唯一约束来约束列时，就会创建唯一索引，但它们是间接索引。你可以针对两个非唯一列，使用以下语法在单个列上创建直接唯一索引：

```
CREATE INDEX common_lookup_nuidx
ON common_lookup (common_lookup_table);
```

你可以使用以下语法将其转换为两列上的非唯一索引：

```
CREATE INDEX common_lookup_nuidx
ON common_lookup (common_lookup_table, common_lookup_column);
```

使索引变为唯一非常简单；你只需在 CREATE INDEX 语句中添加 unique 关键字，例如

```
CREATE UNIQUE INDEX common_lookup_nuidx
ON common_lookup ( common_lookup_table,
common_lookup_column
common_lookup_type );
```

大多数索引使用 B 树（平衡树）。B 树由三种类型的块组成——用于搜索下一级块的根分支块、用于搜索其他分支块的分支块，以及存储行值指针的叶块。B 树是平衡的，因为所有叶块都在同一级别，这意味着搜索到树中任何元素的路径长度相同。所有分支块都存储通过 B 树进行分支决策所需的最小键前缀。

有六种用于创建 B 树索引的模式和几种用于创建位图索引的模式。首先描述 B 树模式，然后是单个位图模式的描述。

## 索引组织表

索引组织表存储在 B 树索引结构的变体中。索引组织表的行存储在由表的主键定义的索引中。B 树中的每个索引条目还保存非键列的值。索引组织表通过主键提供对表行的更快访问，并且行中存在非键列可以省去额外的数据块 I/O。

## 反向键索引

反向键索引是一种 B 树索引，它在保持列顺序的同时反转每个索引键的物理字节顺序。反转键可以解决 B 树索引右侧叶块的竞争问题。此外，字节顺序的反转将插入操作分布到索引中的所有叶键上。

## 升序索引和降序索引

升序索引是 Oracle 的默认设置，它们按二进制值存储字符数据，按从小到大的数字存储数值数据，并按从早到晚的值存储日期。降序索引会反转排序顺序。

你可以通过在创建语句中追加 DESC 关键字来创建复合非唯一降序索引：

```
CREATE INDEX common_lookup_nuidx
ON common_lookup (common_lookup_table, common_lookup_column) DESC;
```

当查询将一些列按升序排序、将其他列按降序排序时，降序索引最有用。Oracle 数据库搜索键值以查找并使用关联的 ROWID 值。

## B 树聚簇索引

B 树聚簇索引是使用聚簇键查找数据的表聚簇。你必须在创建表之前创建聚簇。以下展示了如何创建聚簇：

```
CREATE CLUSTER sales_records ( cost_center_id NUMBER(4) ) SIZE 512;
```

创建索引的语法是

```
CREATE INDEX sales_uidx ON CLUSTER sales_records;
```

最后，你可以这样创建表：

```
CREATE TABLE eastern_region ( <column_list> )
CLUSTER sales_records (cost_center_id);
CREATE TABLE western_region (<column_list>)
CLUSTER sales_records (cost_center_id);
```

这种配置确保两个表的行写入同一文件块中。然后数据库在堆中存储行，并使用索引定位它们。

## 基于函数的索引

基于函数的索引用于高效计算 WHERE 子句中包含函数的语句。Oracle Database 12c 数据库仅在查询的 WHERE 子句中使用函数时才使用基于函数的索引。

你可以使用以下语法创建基于函数的索引：

```
CREATE INDEX employee_uidx
ON employee (salary + commission_percent, salary, commission_percent);
```

当查询包含类似的算术表达式时，会触发该函数：

```
SELECT employee_id
, first_name
, last_name
, (salary + commission_percent) AS annual_salary
FROM employee e
```

