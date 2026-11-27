
您可以使用快速应用开发（RAD）工具或 SQL 的数据定义语言（DDL）来创建表 5-1 中定义的表，如以下代码所示：

```sql
CREATE TABLE CLIENT (
    ClientName    CHAR (30)    NOT NULL,
    Address1      CHAR (30),
    Address2      CHAR (30),
    City          CHAR (25),
    State         CHAR (2),
    PostalCode    CHAR (10),
    Phone         CHAR (13),
    Fax           CHAR (13),
    ContactPerson CHAR (30) );

CREATE TABLE TESTS (
    TestName       CHAR (30)    NOT NULL,
    StandardCharge CHAR (30) );

CREATE TABLE EMPLOYEE (
    EmployeeName   CHAR (30)    NOT NULL,
    Address1       CHAR (30),
    Address2       CHAR (30),
    City           CHAR (25),
    State          CHAR (2),
    PostalCode     CHAR (10),
    HomePhone      CHAR (13),
    OfficeExtension CHAR (4),
    HireDate       DATE,
    JobClassification CHAR (10),
    HourSalComm    CHAR (1) );

CREATE TABLE ORDERS (
    OrderNumber    INTEGER     NOT NULL,
    ClientName     CHAR (30),
    TestOrdered    CHAR (30),
    Salesperson    CHAR (30),
    OrderDate      DATE );

CREATE TABLE RESULTS (
    ResultNumber   INTEGER     NOT NULL,
    OrderNumber    INTEGER,
    Result         CHAR (50),
    DateReported   DATE,
    PrelimFinal    CHAR (1) );
```

这些表通过共享的属性（列）相互关联，如以下列表所述：

- CLIENT 表通过 ClientName 列与 ORDERS 表关联。
- TESTS 表通过 TestName（TestOrdered）列与 ORDERS 表关联。
- EMPLOYEE 表通过 EmployeeName（Salesperson）列与 ORDERS 表关联。
- RESULTS 表通过 OrderNumber 列与 ORDERS 表关联。

如果希望某个表作为关系数据库的组成部分，请使用公共列将该表与数据库中至少一个其他表关联。图 5-1 说明了表之间的关系。

![](img/53aa434bb0522d8a751315156b105fa3_125_0.png)

图 5-1 中的链接说明了四种不同的一对多关系。每个关系中间的菱形显示了关系每一端的最大基数。数字 1 表示关系的“一”端，N 表示关系的“多”端。

- 一个客户可以下多个订单，但每个订单只能由一个客户下单。
- 每个测试可以出现在多个订单中，但每个订单只针对一个测试。
- 每个订单由一名且仅一名员工（或销售人员）接单，但每个销售人员可以（并且希望确实）接多个订单。
- 每个订单可以产生多个初步测试结果和一个最终结果，但每个结果只与一个订单关联。

如代码所示，连接一个表到另一个表的属性在每个表中可以有不同的名称。但是，这两个属性必须具有匹配的数据类型。此时，我尚未包含任何参照完整性约束，以避免一次向您灌输太多概念。我将在本章后面介绍参照完整性，在为理解它打下基础之后。

## 域、字符集、排序规则和翻译

虽然表是数据库的主要组成部分，但其他元素也起作用。在第 1 章中，我将表中列的域定义为该列可能采用的所有值的集合。通过使用约束为表中的列建立明确的域，是设计数据库的重要部分。

使用标准美式英语交流的人并非唯一使用关系数据库的人。其他语言——即使是使用其他字符集的语言——同样工作良好。即使您的数据是英文的，某些应用程序可能仍然需要专用字符集。SQL 使您能够指定要使用的字符集。事实上，如果需要，您可以为表中的每个列使用不同的字符集。这种灵活性在 SQL 以外的语言中通常不可用。

排序规则（或称排序序列）是一组规则，用于确定字符集中的字符串如何相互比较。每个字符集都有一个默认排序规则。在 ASCII 字符集的默认排序规则中，A 在 B 之前，B 在 C 之前。因此，比较将 A 视为小于 B，并将 C 视为大于 B。SQL 使您能够将不同的排序规则应用于字符集。这种程度的灵活性在其他语言中通常不可用，因此您现在有了另一个热爱 SQL 的理由。

有时，您可能以一种字符集对数据库中的数据进行编码，但希望以另一种字符集处理数据。例如，您可能有德语字符集中的数据，但打印机不支持 ASCII 字符集中未包含的德语字符。SQL 允许将字符串从一种字符集转换为另一种字符集。转换可能会将一个字符更改为两个字符，例如当德语 ß 变为 ASCII ß 时，或者将小写字符更改为大写字符。您甚至可以将一种字母表转换为另一种字母表（例如，希伯来语转换为 ASCII）。

## 使用键快速访问数据库

数据库设计的一个好原则是确保数据库表中的每一行都与其他每一行可区分；每一行都应该是唯一的。有时，您可能希望为特定目的（例如统计分析）从数据库中提取数据，在此过程中可能会创建行不一定唯一的表。对于这种有限目的，这种重复无关紧要。但是，您可能以多种方式使用的表不应包含重复行。

键是表中唯一标识一行的属性（或属性组合）。要访问数据库中的一行，您必须有某种方法将该行与所有其他行区分开来。由于键必须是唯一的，它们提供了这种访问机制。

![](img/53aa434bb0522d8a751315156b105fa3_127_0.png)

此外，键绝不能包含空值。如果使用空键，您可能无法区分两个包含空键字段的行。

在兽医实验室示例中，您可以将适当的列指定为键。在 CLIENT 表中，ClientName 是一个好的键。该键可以将每个单独的客户与所有其他客户区分开来。因此，为表中的每一行输入该列的值成为强制性要求。TestName 和 EmployeeName 分别是 TESTS 和 EMPLOYEE 表的好键。OrderNumber 和 ResultNumber 分别是 ORDERS 和 RESULTS 表的好键。请确保为每一行输入唯一值。

键有两种类型：主键和外键。前一段中讨论的键是主键的示例；它们保证唯一性。我将在接下来的两个部分中重点介绍主键和外键。

## 主键

主键是表中具有唯一标识表中行的值的列或列组合。要将键的概念纳入 VetLab 数据库，您可以在创建表时指定表的主键。在以下示例中，单个列就足够了（假设 VetLab 的所有客户都有唯一名称）：

```sql
CREATE TABLE CLIENT (
    ClientName    CHAR (30)    PRIMARY KEY,
    Address1      CHAR (30),
    Address2      CHAR (30),
    City          CHAR (25),
    State         CHAR (2),
    PostalCode    CHAR (10),
    Phone         CHAR (13),
    Fax           CHAR (13),
    ContactPerson CHAR (30)
);
```

PRIMARY KEY 约束替换了 CLIENT 表早期定义中给出的 NOT NULL 约束。PRIMARY KEY 约束隐含 NOT NULL 约束，因为主键不能有空值。

虽然大多数 DBMS 允许您创建没有主键的表，但数据库中的所有表都应该有一个主键。考虑到这一点，请在所有表中替换 NOT NULL 约束。在我的示例中，TESTS、EMPLOYEE、ORDERS 和 RESULTS 表应该具有 PRIMARY KEY 约束，如以下示例所示：

```sql
CREATE TABLE TESTS (
    TestName        CHAR (30)    PRIMARY KEY,
    StandardCharge  CHAR (30) );
```

有时，表中没有单个列可以保证唯一性。在这种情况下，您可以使用复合键——一组在一起使用时保证唯一性的列。假设 VetLab 的一些客户是在多个城市设有办事处的连锁机构。ClientName 不足以区分同一客户的两个分支机构。为处理这种情况，您可以按如下方式定义复合键：

```sql
CREATE TABLE CLIENT (
    ClientName    CHAR (30)    NOT NULL,
    Address1      CHAR (30),
    Address2      CHAR (30),
    City          CHAR (25)    NOT NULL,
    State         CHAR (2),
    PostalCode    CHAR (10),
    Phone         CHAR (13),
    Fax           CHAR (13),
    ContactPerson CHAR (30),
    CONSTRAINT BranchPK PRIMARY KEY
    (ClientName, City)
);
```
