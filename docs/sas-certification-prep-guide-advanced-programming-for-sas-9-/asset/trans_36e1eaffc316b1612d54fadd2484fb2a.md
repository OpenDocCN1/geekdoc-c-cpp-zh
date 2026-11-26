

data values are distributed randomly and more than one value needs to be selected to satisfy the WHERE statement (using an operator other than the equals operator).

## 使用索引的优点和成本

As the preceding examples show, both benefits and costs are associated with using an index. Weighing these benefits and costs is an important part of deciding whether using an index is efficient.

如前面的示例所示，使用索引既有优点也有成本。权衡这些优点和成本是决定使用索引是否高效的重要部分。

The main benefits of using an index include the following:

使用索引的主要优点包括：

- provides fast access to a small subset of observations
- returns values in sorted order
- can enforce uniqueness.

- 提供对小部分观测值的快速访问
- 按排序顺序返回值
- 可以强制唯一性。

The main costs of using an index include the following:

使用索引的主要成本包括：

- requires extra CPU cycles and I/O operations for creating and maintaining an index
- requires increased CPU time and I/O activity for reading the data
- requires extra disk space for storing the index file
- requires extra memory for loading index pages and extra code for using the index.

- 创建和维护索引需要额外的 CPU 周期和 I/O 操作
- 读取数据需要增加的 CPU 时间和 I/O 活动
- 存储索引文件需要额外的磁盘空间
- 加载索引页和使用索引需要额外的内存和额外的代码。

> Note: SAS requires additional buffers when an index file is used. When a data file is opened, SAS opens the index file, but not the indexes. Buffers are not required unless SAS uses an index, but SAS allocates the buffers to prepare for using the index. The number of levels of an index determines the number of buffers that are allocated. The maximum number of buffers is three for data files that are open for input, the maximum number is four for data that is open for update. These buffers can be used for other processing if they are not used for indexes.

> 注：使用索引文件时，SAS 需要额外的缓冲区。打开数据文件时，SAS 会打开索引文件，但不会打开索引。除非 SAS 使用索引，否则不需要缓冲区，但 SAS 会分配缓冲区以准备使用索引。索引的级别数决定分配的缓冲区数量。对于打开以供输入的数据文件，缓冲区的最大数量为三个；对于打开以供更新的数据，最大数量为四个。如果这些缓冲区未用于索引，则可用于其他处理。

## How SAS Selects an Access Method

## SAS 如何选择访问方法

When SAS processes a WHERE expression, it first determines whether to use direct access or sequential access by performing the following steps:

SAS 处理 WHERE 表达式时，首先通过执行以下步骤来确定是使用直接访问还是顺序访问：

- 1. identifies available indexes
- 2. identifies conditions that can be optimized
- 3. estimates the number of observations that qualify
- 4. compares probable resource usage for both methods.

- 1. 识别可用索引
- 2. 识别可优化的条件
- 3. 估计符合条件的观测值数量
- 4. 比较两种方法可能的资源使用情况。

In the next few sections, each step of this process is explained in detail.

在接下来的几个部分中，将详细解释此过程的每个步骤。

## Identifying Available Indexes

## 识别可用索引

### Overview

### 概述

The first step for SAS is to determine whether there are any existing indexes that might be used to process the WHERE expression. Specifically, SAS checks the variable in each condition in the WHERE expression to determine whether the variable is a key variable in an index.

SAS 的第一步是确定是否存在可用于处理 WHERE 表达式的现有索引。具体来说，SAS 检查 WHERE 表达式中每个条件中的变量，以确定该变量是否是索引中的键变量。

![](img/ea7716ce68438c0a4e0a9f5fa8354f08_881_0.png)

SAS can use either a simple index or a composite index to optimize a WHERE expression. To be considered for use in optimizing a single WHERE condition, one of the following requirements must be met:

SAS 可以使用简单索引或复合索引来优化 WHERE 表达式。要考虑用于优化单个 WHERE 条件，必须满足以下要求之一：

- the variable in the WHERE condition is the key variable in a simple index
- the variable in the WHERE condition is the first key variable in a composite index.

- WHERE 条件中的变量是简单索引中的键变量
- WHERE 条件中的变量是复合索引中的第一个键变量。

SAS indexes all indexes that are defined on any variable in the WHERE expression. However, no matter how many indexes are available, SAS can use only one index to process a WHERE expression. So, if multiple indexes are available, SAS must choose between them.

SAS 会对 WHERE 表达式中任何变量上定义的所有索引进行索引。但是，无论有多少个索引可用，SAS 只能使用一个索引来处理 WHERE 表达式。因此，如果有多个索引可用，SAS 必须在它们之间进行选择。

When SAS looks for available indexes, there are three possible outcomes:

当 SAS 查找可用索引时，有三种可能的结果：

| If... | Then... |
|---|---|
| there is no index defined on any variables in the WHERE expression | SAS does not continue with the decision process. SAS must use sequential access to process the WHERE expression. |
| there is one available index that is defined on one or more variables in the WHERE expression | SAS continues with the decision process and determines whether using the available index is more efficient than using sequential access. |
| there are multiple available indexes, each of which is defined on one or more of the variables in the WHERE expression | SAS continues with the decision process. SAS must choose between the available indexes in the next few steps. SAS tries to select the index that satisfies the most conditions and that selects the smallest subset of observations. |

| 如果... | 那么... |
|---|---|
| WHERE 表达式中的任何变量上未定义索引 | SAS 不会继续决策过程。SAS 必须使用顺序访问来处理 WHERE 表达式。 |
| 有一个可用索引，该索引定义在 WHERE 表达式的一个或多个变量上 | SAS 将继续决策过程，并确定使用可用索引是否比使用顺序访问更高效。 |
| 有多个可用索引，每个索引都定义在 WHERE 表达式的一个或多个变量上 | SAS 将继续决策过程。SAS 必须在接下来的几个步骤中在可用索引之间进行选择。SAS 尝试选择满足最多条件且选择最小观测值子集的索引。 |

> Note: If a program specifies both a WHERE expression and a BY statement, SAS looks for one index that satisfies conditions for both. If such an index is not found, the BY statement takes precedence so that SAS can ensure that the data is returned in sorted order. With a BY statement, SAS cannot use an index to optimize a WHERE expression if the optimization invalidates the BY order.

> 注：如果程序同时指定了 WHERE 表达式和 BY 语句，SAS 会查找一个同时满足两者条件的索引。如果未找到此类索引，则 BY 语句优先，以便 SAS 可以确保以排序顺序返回数据。使用 BY 语句时，如果优化会使 BY 顺序失效，SAS 无法使用索引来优化 WHERE 表达式。

### Example: Identifying One Available Index

### 示例：识别一个可用索引

Suppose you submit a program that contains the following WHERE statement, and suppose that the data set has one index, as shown below:

假设你提交的程序包含以下 WHERE 语句，并且假设数据集有一个索引，如下所示：

| WHERE Statement | Available index |
|---|---|
| where delivery_date='02jul2000'd | simple index defined on Delivery_Date |

| WHERE 语句 | 可用索引 |
|---|---|
| where delivery_date='02jul2000'd | 定义在 Delivery_Date 上的简单索引 |

This WHERE expression has one condition, and the variable in that condition (Delivery_Date) is the key variable in the simple index. If all other requirements for optimization are met in later steps, then SAS can use this index to optimize the WHERE expression.

此 WHERE 表达式具有一个条件，该条件中的变量 (Delivery_Date) 是简单索引中的键变量。如果在后续步骤中满足优化的所有其他要求，则 SAS 可以使用此索引来优化 WHERE 表达式。

Likewise, if the only available index is a composite index in which Delivery_Date is the first key variable, then SAS can use the index if all other requirements for optimization are met.

同样，如果唯一可用的索引是复合索引，且 Delivery_Date 是第一个键变量，那么在满足优化的所有其他要求的情况下，SAS 可以使用该索引。

Even if a WHERE statement has multiple conditions, SAS can use either a simple index or a composite index to optimize just one of the conditions. For example, suppose your program contains a WHERE statement that has two conditions, and suppose that the data set has one index, as shown below:

即使 WHERE 语句有多个条件，SAS 也可以使用简单索引或复合索引来优化其中的一个条件。例如，假设你的程序包含一个有两个条件的 WHERE 语句，并且假设数据集有一个索引，如下所示：

| WHERE Statement | Available Index |
|---|---|
| where order_date='01jan2000'd and delivery_date='02jun2000'd; | simple index defined on Delivery_Date |

| WHERE 语句 | 可用索引 |
|---|---|
| where order_date='01jan2000'd and delivery_date='02jun2000'd; | 定义在 Delivery_Date 上的简单索引 |

Assuming that all other requirements for optimization are met, SAS can use this index to optimize the second condition in this WHERE expression.

假设满足优化的所有其他要求，SAS 可以使用此索引来优化此 WHERE 表达式中的第二个条件。

### Example: Identifying Multiple Available Indexes

### 示例：识别多个可用索引

Suppose your program contains a WHERE statement with two conditions, and suppose that each condition references a key variable in a different index, as shown below:

假设你的程序包含一个有两个条件的 WHERE 语句，并且每个条件都引用不同索引中的键变量，如下所示：

| WHERE Statement | Available Index |
|---|---|
| where order_date='01jan2000'd and delivery_date='02jun2000'd; | • simple index defined on Order_Date<br>• simple index defined on Delivery_Date. |

| WHERE 语句 | 可用索引 |
|---|---|
| where order_date='01jan2000'd and delivery_date='02jun2000'd; | • 定义在 Order_Date 上的简单索引<br>• 定义在 Delivery_Date 上的简单索引。 |

Although two indexes are available, SAS can use only one index to optimize a WHERE statement. In a later step of the process, SAS will try to select the index that satisfies the most conditions and that selects the smallest subset of observations.

虽然有两个索引可用，但 SAS 只能使用一个索引来优化 WHERE 语句。在过程的后续步骤中，SAS 将尝试选择满足最多条件且选择最小观测值子集的索引。

## Compound Optimization

## 复合优化

SAS usually uses an index to process just one condition, no matter how many conditions and variables a WHERE expression contains. However, in a process called compound optimization, SAS can use a composite index to optimize multiple conditions on multiple variables, which are joined with a logical operator such as AND. Constructing your WHERE expression to take advantage of multiple key variables in a single index can greatly improve performance.

SAS 通常使用索引仅处理一个条件，无论 WHERE 表达式包含多少个条件和变量。但是，在称为复合优化的过程中，SAS 可以使用复合索引来优化多个变量上的多个条件，这些条件通过 AND 等逻辑运算符连接。构建 WHERE 表达式以利用单个索引中的多个键变量可以大大提高性能。

In order for compound optimization to occur, at least the first two key variables in the composite index must be used in the WHERE conditions. Later in this chapter, you will learn about other requirements that must be met in order for compound optimization to occur.

要发生复合优化，复合索引中至少前两个键变量必须用于 WHERE 条件。在本章后面，你将了解发生复合优化必须满足的其他要求。

Note: The WHERE expression can also contain non-indexed variables, and the key variables and non-indexed variables can appear in any order in the expression.

注：WHERE 表达式还可以包含未索引的变量，键变量和未索引的变量可以在表达式中以任何顺序出现。

### Example: Composite Index That Can Be Used to Optimize Multiple Conditions

### 示例：可用于优化多个条件的复合索引

Suppose your program contains a WHERE statement that has two conditions, and suppose that each condition references one of the first two key variables in a composite index:

假设你的程序包含一个有两个条件的 WHERE 语句，并且每个条件都引用复合索引中前两个键变量之一：

| WHERE Statement | Available index |
|---|---|
| where order_date='01jan2000'd and delivery_date='02jul2000'd; | composite index defined on the following variables: Order_Date (first key variable) Delivery_Date (second key variable) Product_ID (third key variable) |

| WHERE 语句 | 可用索引 |
|---|---|
| where order_date='01jan2000'd and delivery_date='02jul2000'd; | 定义在以下变量上的复合索引：Order_Date（第一个键变量）Delivery_Date（第二个键变量）Product_ID（第三个键变量） |

Because the two variables that are referenced in the WHERE expression are the first two key variables in the composite index, SAS can use the composite index for compound optimization if the WHERE conditions meet all other requirements for optimization.

因为 WHERE 表达式中引用的两个变量是复合索引中的前两个键变量，如果 WHERE 条件满足优化的所有其他要求，SAS 可以使用复合索引进行复合优化。

### Example: Composite Index That Can Be Used to Optimize One Condition

### 示例：可用于优化一个条件的复合索引

The following WHERE statement also contains two conditions, and each condition references one of the variables in the composite index:

以下 WHERE 语句也包含两个条件，每个条件都引用复合索引中的一个变量：

| WHERE Statement | Available index |
|---|---|
| where order_date='01jan2000'd and product_id='220101400106'; | composite index defined on the following variables: Order_Date (first key variable) Delivery_Date (second key variable) Product_ID (third key variable) |

| WHERE 语句 | 可用索引 |
|---|---|
| where order_date='01jan2000'd and product_id='220101400106'; | 定义在以下变量上的复合索引：Order_Date（第一个键变量）Delivery_Date（第二个键变量）Product_ID（第三个键变量） |

As in the previous WHERE statement, Order_Date is the first key variable in the index. However, in this situation, the composite index can be used to optimize only the first condition. The second condition references the third key variable, Product_ID, but the WHERE expression does not reference the second key variable, Delivery_Date. Without a reference to both the first and second key variables, compound optimization cannot occur.

与前面的 WHERE 语句一样，Order_Date 是索引中的第一个键变量。但是，在此情况下，复合索引只能用于优化第一个条件。第二个条件引用第三个键变量 Product_ID，但 WHERE 表达式未引用第二个键变量 Delivery_Date。如果不同时引用第一个和第二个键变量，则无法发生复合优化。

### Example: Composite Index That Cannot Be Used for Optimizing

### 示例：不可用于优化的复合索引

Now suppose your program contains a WHERE statement that references only the second and third key variables in the composite index, as shown below:

现在假设你的程序包含一个 WHERE 语句，该语句仅引用复合索引中的第二个和第三个键变量，如下所示：

