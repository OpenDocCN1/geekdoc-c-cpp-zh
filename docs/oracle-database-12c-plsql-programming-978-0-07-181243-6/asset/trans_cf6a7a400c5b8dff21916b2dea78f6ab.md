

你可以使用以下 DML 语句向 start_date 列添加非空约束：

```
SQL> ALTER TABLE calendar
   2 MODIFY (start_date DATE NOT NULL );
```

上述语句唯一的问题是它会创建一个系统生成名称的非空约束。最佳做法是为约束指定名称，如下所示：

```
SQL> ALTER TABLE calendar
   2 MODIFY (start_date DATE CONSTRAINT nn_calendar_1 NOT NULL );
```

现在你已经知道如何重命名列和更改列数据类型。下一节将向你展示如何删除列和约束。

## 删除列和约束

你很少会从表中删除列，但语法很简单。你可以使用以下语句从 calendar 表中删除 short_month_name 列：

```
SQL> ALTER TABLE calendar
   2 DROP COLUMN short_month_name;
```

当列涉及表约束（跨两个或多个列的约束）时，删除列会遇到问题。例如，当多列唯一约束引用的列时，尝试从 contact 表中删除 middle_name 列会失败。该语句如下所示：

```
SQL> ALTER TABLE contact
   2 DROP COLUMN middle_name;
```

它将引发以下错误消息：

```
DROP COLUMN middle_name
            *
ERROR at line 2:
ORA-12991: column is referenced in a multi-column constraint
```

Oracle Database 12c 及其前身不允许你删除多列唯一约束的成员列。你必须先删除约束，再删除列，然后在任何剩余列上创建新的唯一约束。

![](img/c6a9fe25b56d6a929c5823c3d9577ddc_818_0.png)

**注意** 当表包含数据时删除列会导致物理文件中的存储碎片化。

删除约束很简单，因为你只需要知道约束的名称。以下语句从 contact 表中删除 unique_name 约束：

```
SQL> ALTER TABLE contact
   2 DROP CONSTRAINT unique_name;
```

关于在 Oracle 数据库中添加、修改和删除列和约束的讨论到此结束。

## 索引

索引是保存搜索树的结构，这些搜索树帮助 SQL 语句更快地查找感兴趣的行。这些搜索树可以是平衡树（B 树）、哈希映射和其他映射数据结构。

以下是在 Oracle 中修复索引的一些主要原因，所有这些操作都使用 ALTER 语句执行：

- 重建或合并现有索引
- 释放未使用的空间或分配新空间
- 启用并指定存储索引的并行度
- 更改存储参数以提高索引性能
- 启用或禁用日志记录
- 启用或禁用键压缩
- 将索引标记为不可用
- 使索引不可见
- 重命名索引
- 开始或停止索引使用监控

接下来的小节将从开发人员的角度回顾使用索引的一些基础知识。

显然，存储和并行优化属于 DBA 的职责范围，因为他们了解 CPU、内存和磁盘空间等关键资源。

## 索引的原型和用法

Oracle ALTER INDEX 语句允许你管理索引，DROP INDEX 语句允许你删除索引。你还可以使用 ALTER TABLE 语句使主键列使用索引。

ALTER INDEX 语句的原型（不包括 DBA 选项）如下所示：

```
ALTER INDEX [schema_name.]index_name [COMPILE] |
[{ENABLE | DISABLE}] |
[UNUSABLE] |
[REBUILD [PARTITION partition_clause |
[SUBPARTITION subpartition_clause |
(REVERSE | NOREVERSE])]] |
[VISIBLE | INVISIBLE] |
[RENAME TO new_index_name] |
[COALESCE] |
[{MONITORING | NOMONITORING} USAGE] |
```

当开发人员发现查询吞吐量不佳时，首先想做的就是禁用索引以查看其对代码的影响。我将向你展示如何操作，但通常最好是修改查询，使其不使用索引，方法是将空字符串连接到字符串，或向数字或日期添加 0。

## 启用和禁用索引

必要时，可以按以下方式启用索引：

```
ALTER INDEX nk_rental_item ENABLE;
```

或者你可以禁用它：

```
ALTER INDEX nk_rental_item DISABLE;
```

有时你希望将索引标记为需要重建。你可以使用 UNUSABLE 关键字：

```
ALTER INDEX nk_rental_item UNUSABLE;
```

## 重建和合并索引

你可以使用以下语句重建索引，前提是它不是分区索引：

```
ALTER INDEX nk_rental_item REBUILD;
```

如果没有空间在线重建索引，可以尝试离线重建，或者合并索引。合并类似于磁盘碎片整理。当你合并索引时，它会重新组织数据并保留完全空闲的块，从而消除释放和重新分配块的开销。许多 DBA 选择合并索引，因为速度快、无需锁定，且对增量磁盘空间要求最小。

此语法用于合并索引：

```
ALTER INDEX nk_rental_item COALESCE;
```

## 可见和不可见索引

可见或不可见的概念可能看起来很奇怪，但 VISIBLE 和 INVISIBLE 关键字可以使索引对基于成本的优化器可见或不可见。INSERT、UPDATE 和 DELETE 等 DML 语句会维护不可见索引，但查询不会使用它。作为一条规则，从 Oracle Database 11g 开始，你希望优化器能够看到索引。你可以通过检查 ALL_、DBA_ 或 USER_INDEXES 视图中的 visibility 列来发现索引是否不可见。

### 提示

当 DBA 将 OPTIMIZER_USE_INVISIBLE_INDEXES 参数设置为 true 时，将索引设置为 INVISIBLE 没有意义，因为这会使所有不可见索引变为可见。

你可以使用以下语句使索引可见：

```
ALTER INDEX nk_rental_item VISIBLE;
```

## 重命名索引

如果你最初选择的索引名称描述不够清楚，可以考虑重命名索引。语法如下：

```
ALTER INDEX nk_rental_item RENAME TO naturalkey_rental_item;
```

## 使用现有索引

你可以使用 ALTER TABLE 语句让表的主键列使用现有索引，如下所示：

```
ALTER TABLE rental_item ENABLE PRIMARY KEY USING nk_rental_item;
```

不要忘记，数据目录中的一些视图可以让你查看已创建的索引。

## 对象类型

作为回顾，Oracle 提供三种对象类型——即用户定义类型（UDT）。Oracle 提供三类用户定义的 SQL 数据类型：对象类型（可能包含方法）、ADT（单列集合）和 UDT（对象类型集合）。

本节讨论如何修改现有对象类型，即使该对象类型有依赖它的依赖对象。当我们构建一个用户定义类型，并在其之上构建另一个类型时，一个对象类型就依赖于另一个对象类型。这类似于类通过添加新属性（或字段）和方法来继承其父类。这会创建依赖关系，很像房屋的地基（父类）限制了承重墙（子类）的建造位置。幸运的是，从 Oracle 9i 开始，Oracle 为我们提供了在对象类型之上已有对象构建的情况下演进数据类型的能力。延续房屋类比，这种能力使我们能够完成建造商无法做到的事：在没有混凝土地基的地方建造承重墙，因为混凝土地基会神奇地在我们的墙下方自行延伸。

如第 11 章所述，对象类型可以是临时对象或持久对象。临时对象允许我们的函数、过程、包或对象类型使用它。当我们将其用作表中列的数据类型时，临时对象会被提升为永久对象。只有持久对象在创建它的数据库实例范围内持有唯一标识符。

本节描述如何修改对象类型，而不是对象类型的集合，因为集合是对象类型的离散形式。对象类型的功能为我们提供了更大的灵活性和集合的一组功能（有关集合的详细信息，请参阅第 6 章）。但是，集合最终功能的负面是，我们无法在普通集合中存储特化集合（构建在其他对象类型之上的对象类型）。不过，我们可以创建将普通集合作为构造函数参数的对象类型。这种方法随后要求我们编写一个访问器方法（getter 方法的花哨说法），以从我们的对象类型本身返回集合数据类型。这种对象类似于龟壳，保护集合免受未显式调用我们的 getter 方法的访问，这意味着在对象中封装（隐藏细节）我们的代码。

创建对象类型的语法在本附录前面的“CREATE 语句”部分的“对象类型”小节中提供。但是，我在这一节中使用了一个不同的对象类型来向你展示如何演进类型。本示例中的基类型成为我们构建的平台，就像房屋的混凝土地基一样。基类型拥有最少的信息和最少的方法，以确保它们更灵活地进行扩展。你可以通过创建在其之上构建的对象类型来扩展它们。

演进对象类型时，你有三个选项：

- 添加或删除属性（或字段）
- 修改属性的长度、精度或小数位数
- 将类型的最终性从 FINAL 更改为 NOT FINAL 或反之

为了向你展示如何扩展功能，示例首先构建最小单元，并使用 ALTER 语句向对象类型添加属性（相当于表中的列）和方法。

在这种情况下，我们可以构建的最小对象类型是

```
SQL> CREATE OR REPLACE
  2   TYPE base_t IS OBJECT
  3   ( obj_id NUMBER )
  4   NOT FINAL;
  5  /
```

