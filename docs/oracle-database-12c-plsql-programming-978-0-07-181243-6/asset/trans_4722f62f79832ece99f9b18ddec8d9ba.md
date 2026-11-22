
- 会从等效的 %ROWTYPE、记录类型和对象类型返回值隐式转换为关联数组结构。
- 在使用全球化设置（例如 NLS_COMP 或 NLS_SORT 初始化参数）的任何数据库中，使用字符串作为索引值时需要特殊处理。

> **提示**
> 
> 当数据库运行期间国家语言支持（NLS）字符集发生变化时，用作索引的唯一字符串可能会遇到排序差异。

以下小节介绍如何在 PL/SQL 程序中最佳地使用关联数组。

## 定义和使用关联数组

在 PL/SQL 中定义关联数组的语法有两种可能性。一种是

```
CREATE OR REPLACE TYPE type_name AS TABLE OF base_type [ NOT NULL ]
INDEX BY [ PLS_INTEGER | BINARY_INTEGER | VARCHAR2( size ) ];
```

嵌套表中启用或禁用空值的相同问题也适用于关联数组。作为一条规则，你应该确保数组中的数据不为空。你可以通过编程方式实现，也可以在定义关联数组时启用约束。这是一个需要根据具体情况做出的决定。

你可以使用负数、正数或零作为关联数组的索引值。

PLS_INTEGER 和 BINARY_INTEGER 数据类型都是非约束类型，它们在 Oracle Database 12c 中映射到 C/C++、C# 和 Java 的调用规范。

在 PL/SQL 中定义关联数组的另一种可能语法是

```
CREATE OR REPLACE TYPE type_name AS TABLE OF base_type [ NOT NULL ]
INDEX BY key_type;
```

key_type 选项允许你在 PLS_INTEGER 和 BINARY_INTEGER 之外使用 VARCHAR2、STRING 或 LONG 数据类型。VARCHAR2 和 STRING 都需要大小定义。LONG 数据类型不需要大小定义；但是，LONG 数据类型被视为已弃用，因此建议避免使用。

如前所述，与 SQL varray 和表集合不同，关联数组不需要初始化且不能调用构造函数。除此之外，关联数组与 SQL varray 和表集合之间唯一的重大区别在于它们的使用位置。关联数组仅限于纯 PL/SQL 作用域。你可以使用基础对象类型、记录数据类型或标量数据类型创建关联数组。记录类型也可以包含嵌入的对象类型。

以下小节分别介绍如何处理标量数据类型和复合数据类型的关联数组。

## 标量数据类型的关联数组

处理标量数据类型的关联数组比处理复合数据类型的关联数组更简单。这种集合类型是一种 ADT，与复合数据类型的集合有一些差异。一个差异是 Oracle Database 12c 将 ADT 的值作为 column_value 列返回，而它按字段名称返回复合基础类型的值。

使用关联数组时，你可以选择使用数值索引或键（或字符串）索引。接下来的两个小节分别介绍数值索引关联数组和键索引关联数组。

## 数值索引关联数组

为了演示，假设你将关联数组与 SQL varray 或表集合混淆，并在声明块中尝试构造关联数组的实例，如下面的程序所示：

```
SQL> DECLARE
  2  /* Define an associative array of a scalar data type. */
  3  TYPE suit_table IS TABLE OF VARCHAR2 (7 CHAR)
  4  INDEX BY BINARY_INTEGER;
  5  /
  6  /* Declare and attempt to construct an object. */
  7  lv_suit CARD_TABLE := suit_table('Club','Heart','Diamond','Spade');
  8  BEGIN
  9  NULL;
 10  END;
 11  /
```

第 3 行和第 4 行的关联数组定义没有问题。但是，第 7 行尝试分配构造函数的结果会引发 PLS-00222 不在作用域中错误，如下所示，因为关联数组没有可调用的构造函数：

```
lv_suit CARD_TABLE := suit_table('Club','Heart','Diamond','Spade');
*
ERROR at line 7:
ORA-06550: line 7, column 25:
PLS-00222: no function with name 'SUIT_TABLE' exists in this scope
ORA-06550: line 7, column 9:
PL/SQL: Item ignored
```

第 7 行失败的原因是 INDEX BY 子句使集合成为关联数组，而不是嵌套表。如前所述，你不能对关联数组调用构造函数，因为不存在这样的构造函数。

为关联数组赋值的正确方法是在执行块或异常块中逐个赋值。每次赋值提供一个值和一个索引值，索引值可能是连续的，也可能不是。作为一条规则，它们是连续值，但你的程序读取它们时不能保证它们是连续的（这就是为什么你需要小心如何在程序中读取它们的原因）。

重新编写的程序（排除了重复的声明块）如下

```
SQL> DECLARE
...
  8  BEGIN
  9  /* Assign values to an ADT. */
 10  lv_suit(1) := 'Club';
 11  lv_suit(2) := 'Heart';
 12  lv_suit(3) := 'Diamond';
 13  lv_suit(4) := 'Spade';
 14
 15  /* Loop through a densely populated indexed collection. */
 16  FOR i IN lv_suit.FIRST..lv_suit.LAST LOOP
 17    dbms_output.put_line(lv_suit(i));
 18  END LOOP;
 19  END;
 20  /
```

第 10 行到第 13 行将一副牌的花色分配给卡片花色关联数组。第 17 行打印 lv_suit 关联数组的元素。

掌握基础知识后，让我们重新审视对象类型的关联数组。你可以像这样创建所需的 suit_object 对象类型：

```
SQL> CREATE OR REPLACE
 2  TYPE suit_object IS OBJECT
 3   ( suit VARCHAR2(7) );
 4  /
```

suit_object 模仿了前两个程序中使用的标量数据类型。尽可能贴近前两个示例，以下展示了如何实现对象类型的数值索引关联数组：

```
SQL> DECLARE
  2  /* Define an associative array of an object type. */
  3  TYPE suit_table IS TABLE OF suit_object
  4   INDEX BY BINARY_INTEGER;
  5
  6  /* Declare an associative array. */
  7  lv_suit SUIT_TABLE;
  8
  9  BEGIN
 10 /* Populate elements of the associative array. */
 11 lv_suit(1) := suit_object('Club');
 12 lv_suit(2) := suit_object('Heart');
 13 lv_suit(3) := suit_object('Diamond');
 14 lv_suit(4) := suit_object('Spade');
 15
 16 /* Read the object type contents. */
 17 FOR i IN 1..lv_suit.COUNT LOOP
 18   dbms_output.put_line(lv_suit(i).suit);
 19 END LOOP;
 20
 21 END;
 22 /
```

第 3 行和第 4 行定义局部关联数组。第 7 行将 lv_suit 变量声明为关联数组。你应该注意，lv_suit 变量的声明不使用构造函数。这是因为只构造关联数组的元素。第 10 行到第 13 行将构造的 suit_object 实例分配给关联数组的数值索引元素。本章后面的“复合数据类型的关联数组”部分介绍了如何处理复合数据类型的元素。

## 键（或字符串）索引关联数组

掌握了 SQL 和 PL/SQL 关联数组之间的区别后，你知道不能调用不存在的构造函数。你还知道 SQL varray 和表集合仅使用数值索引。关联数组允许你创建带有键或字符串索引的集合，本节展示了如何实现它们。

与前一个程序创建卡片集合不同，以下程序为每张卡片分配一个数字。数字卡片分配其各自的数字，A 分配 1，而 J、Q、K 牌面卡片分别映射到数字 11、12 和 13。

```
SQL> DECLARE
  2  /* Variable name carries meaning. */
  3  current VARCHAR2(5);
  4
  5  /* Define an associative array of a scalar data type. */
  6  TYPE card_table IS TABLE OF NUMBER
  7  INDEX BY VARCHAR2(5);
  8
  9  /* Declare and attempt to construct an object. */
 10  lv_card CARD_TABLE;
 11  BEGIN
 12    /* Assign values to an ADT. */
 13    lv_card('One') := 1;
 14    lv_card('Two') := 2;
 
    ...
 24  lv_card('Queen') := 12;
 25  lv_card('King') := 13;
 26
 27  /* Set the starting point. */
 28  current := lv_card.FIRST; -- First alphabetical key.
 29
 30  /* Check pseudo index value less than last index value. */
 31  WHILE (current < lv_card.LAST) LOOP
 32    /* Print current value. */
 33    dbms_output.put_line(
 34    'Values ['||current||'] ['||lv_card(current)||']');
 35
 36    /* Shift the index to the next value. */
 37    current := lv_card.NEXT(current);
 38  END LOOP;
 39  END;
 40  /
```

第 7 行将索引定义为五个字符的字符串。第 13 行到第 25 行将数字分配给字符串索引值。第 28 行通过初始化第一个索引值，为进入 WHILE 循环提供保障。WHILE 循环按从低到高的顺序读取索引，即按字母顺序。这意味着程序打印

```
Values [Ace] [1]
Values [Eight] [8]
Values [Five] [5]
...
```
