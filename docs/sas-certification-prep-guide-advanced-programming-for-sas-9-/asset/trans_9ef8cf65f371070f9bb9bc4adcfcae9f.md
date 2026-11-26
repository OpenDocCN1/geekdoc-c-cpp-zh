

## 处理 SAS 数据集外的查找值

### 概述

请记住，查找表不一定非要是 SAS 数据集。假设您想将基表的数据与未存储在 SAS 数据集中的查找值相结合。您可以使用以下技术将查找值硬编码到程序中：

- IF-THEN/ELSE 语句
- SAS 数组
- 用户定义的 SAS 格式。

### IF-THEN/ELSE 语句

您应熟悉 IF-THEN/ELSE 语句的语法和用法。总体而言，这种技术易于使用且易于理解。由于其简单性，并且您可以将其与其他 DATA 步语法一起使用，因此 IF-THEN/ELSE 语句作为执行查找操作的技术非常灵活。如果查找值未存储在数据集中，您可以使用此技术；如果查找值存储在数据集中，您可以使用它来处理基表与查找表之间的任何可能关系。您可以使用它来检索单个或多个值。例如，您可以使用 DO 组根据条件提供多个值。

请记住，这种技术需要维护。如果您预期查找值会更改且查找值数量较多，或者在多个程序中使用查找值，那么维护程序中 IF-THEN/ELSE 语句所需的资源可能使这种技术不合适。此外，这种技术可能导致程序过长，甚至导致程序因超时而无法执行。

### 示例：使用 IF-THEN/ELSE 语句合并数据

假设您有一个名为 MyLib.Employees 的数据集，其中包含员工信息。MyLib.Employees 包含一个名为 IDnum 的变量，用于记录每个员工的唯一身份证号码。如果您想将 MyLib.Employees 的数据与未存储在数据集中的员工出生日期列表相结合，可以使用 IF-THEN/ELSE 语句来实现。

```
data mylib.employees_new;
  set mylib.employees;
  if IDnum=1001 then Birthdate='01JAN1963'd;
  else if IDnum=1002 then Birthdate='08AUG1946'd;
  else if IDnum=1003 then Birthdate='23MAR1950'd;
  else if IDnum=1004 then Birthdate='17JUN1973'd;
run;
```

注意：MyLib.Employees 是一个虚构的数据集，用于本示例以及接下来两页中的示例。

### SAS 数组

您应熟悉 ARRAY 语句的语法和用法。使用 ARRAY 语句，您可以将查找值硬编码到程序中，也可以从数据集将其读入数组。SAS 数组的元素按位置引用。也就是说，您使用数值作为指向数组元素的指针，因此您必须能够按位置或根据另一个数值来识别数组元素。您可以使用多个值或数值数学表达式来确定要返回的数组元素。使用此技术不需要精确匹配。

将整个数组加载到内存中的内存要求可能是使用 ARRAY 语句执行表查找的一个缺点。此外，此技术只能从查找操作中返回单个值。最后，数组的维度必须在编译时提供，可以通过硬编码或使用宏变量来实现。

### 示例：使用 ARRAY 语句合并数据

我们将考虑将 MyLib.Employees 的数据与查找值列表相结合的示例。请记住，MyLib.Employees 包含员工数据，其中包括其身份证号码 (IDnum)，但不包括其出生日期。您可以使用 ARRAY 语句将出生日期硬编码到名为 birthdates 的临时数组中，然后使用该数组将出生日期与 MyLib.Employees 中的数据相结合。

在以下 DATA 步中，指定为数组下标的值对应于基表 MyLib.Employees 中变量 IDnum 的值。新变量 Birthdate 的赋值语句根据 IDnum 的当前值从 birthdates 数组中检索一个值。

```
data mylib.employees_new;
   array birthdates{1001:1004} _temporary_ ('01JAN1963'd
                                          '08AUG1946'd '23MAR1950'd '17JUN1973'd);
   set mylib.employees;
   Birthdate=birthdates(IDnum);
run;
```

### 用户定义的 SAS 格式

您应熟悉带有 VALUE 语句的 FORMAT 过程的语法和用法。您可以在创建 SAS 数据集的 DATA 步或 PROC 步中使用 FORMAT 或 ATTRIB 语句，将格式永久关联到变量。在 DATA 步中，您可以在赋值语句中使用 PUT 语句，以便仅在 PUT 函数执行期间使用该格式。在 DATA 步或 PROC 步中，您可以在 WHERE 语句中使用 PUT 函数，以便仅在 PUT 函数执行期间使用该格式。

使用格式合并数据的一个优点是，您不必创建新的 SAS 数据集即可执行查找。格式可用于将数据折叠为类别，也可用于扩展数据，并且可以在不创建新变量的情况下更改报表的外观。您可以创建多个格式，并在同一 DATA 或 PROC 步中全部使用它们。

FORMAT 过程使用二分查找（一种快速搜索技术）在查找表中进行搜索。使用此技术的另一个好处是维护是集中化的；如果查找值更改，您只需在一个位置（在格式中）更改它，每个使用该格式的程序都将使用新值。

另一方面，FORMAT 过程要求将整个格式加载到内存中以进行二分查找，因此如果查找值数量较多，此技术可能比其他技术使用更多内存。

### 示例：使用 FORMAT 过程合并数据

再次假设，数据集 MyLib.Employees 根据员工身份证号码 (IDnum) 包含员工信息，但不包含员工的出生日期。您可以使用格式将员工的出生日期与存储在 MyLib.Employees 中的数据相结合。

以下 PROC FORMAT 步使用 VALUE 语句将查找值硬编码到 BIRTHDATE 格式中。然后，DATA 步使用 PUT 函数将格式中的查找值与 IDnum 的值相关联，使用 INPUT 函数将查找值与 DATE9. 输入格式相关联，并将格式化的值分配给名为 Birthdate 的新变量。

```
proc format;
   value birthdate 1001 = '01JAN1963'
                   1002 = '08AUG1946'
                   1003 = '23MAR1950'
                   1004 = '17JUN1973';
run;

data mylib.employees_new;
   set mylib.employees;
   Birthdate=input (put (IDnum,birthdate.),date9.);
run;
```

### 使用 DATA 步匹配合并合并数据

### DATA 步匹配合并

您应该已经知道，当每个输入数据集都有一个共同的 BY 变量时，如何在 DATA 步中合并多个数据集。当您使用 MERGE 语句执行表查找操作时，查找值必须存储在一个或多个 SAS 数据集中。此外，此技术要求基表和查找表（或表）必须按 BY 变量（或变量）排序或建立索引。

只要所有输入数据集都有一个共同的 BY 变量，您就可以在 MERGE 语句中指定任意数量的输入数据集。此外，MERGE 语句可以合并任何大小的数据集。MERGE 语句能够返回多个值，并且您可以使用多个 BY 变量来执行依赖于多个变量的查找。MERGE 语句默认返回匹配项和不匹配项，但您可以使用 DATA 步语法仅返回精确匹配项或仅包含查找表中的特定值。

### 注意：

虽然您可以使用 MERGE 语句合并具有任何类型关系的源中的数据，但在处理多对多匹配时，此技术可能无法产生所需的结果。当数据集在 a 中合并时
