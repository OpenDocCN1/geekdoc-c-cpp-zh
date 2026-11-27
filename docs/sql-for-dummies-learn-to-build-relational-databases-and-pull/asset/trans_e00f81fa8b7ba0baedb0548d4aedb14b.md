

## 维护数据完整性

只有当你合理确信数据库中包含的数据是正确时，该数据库才有价值。例如，在医疗、航空和航天器数据库中，错误的数据可能导致人员伤亡。其他应用程序中的错误数据后果可能没那么严重，但仍可能造成损害。数据库设计师必须尽力确保错误的数据永远不会进入他们生产的数据库。这并非总是可行，但至少可以确保无效的数据得到维护。数据库系统满足为其建立的约束。例如，如果数据库字段为 Date 类型，DBMS 应该拒绝向该字段输入任何不是有效日期的条目。

有些问题无法在数据库级别阻止。应用程序员必须在问题损坏数据库之前拦截这些问题。所有以任何方式负责处理数据库的人都必须时刻意识到对数据完整性的威胁，并采取适当措施消除这些威胁。

数据库可能会经历几种截然不同的完整性类型——以及许多可能影响完整性的问题。在以下部分中，我将讨论三种完整性类型：实体完整性、域完整性和参照完整性。我还将探讨一些可能威胁数据库完整性的问题。

### 实体完整性

数据库中的每个表都对应现实世界中的一个实体。该实体可能是物理的或概念的，但在某种意义上，实体的存在独立于数据库。如果表与其建模的实体完全一致，则该表具有实体完整性。要具有实体完整性，表必须有一个唯一标识表中每一行的主键。没有主键，你无法确定检索到的行就是你想要的那一行。

要维护实体完整性，请务必指定构成主键的列（或列组）为 NOT NULL。此外，必须将主键约束为 UNIQUE。某些 SQL 实现允许你将此类约束添加到表定义中。然而，对于其他实现，你必须在指定如何向表中添加、更改或删除数据之后，稍后再应用该约束。

确保主键既是 NOT NULL 又是 UNIQUE 的最佳方法是在创建表时为键指定 PRIMARY KEY 约束，如以下示例所示：

```
CREATE TABLE CLIENT (
    ClientName   CHAR (30)   PRIMARY KEY,
    Address1     CHAR (30),
    Address2     CHAR (30),
    City         CHAR (25),
    State        CHAR (2),
    PostalCode   CHAR (10),
    Phone        CHAR (13),
    Fax          CHAR (13),
    ContactPerson CHAR (30)
);
```

另一种方法是将 NOT NULL 与 UNIQUE 结合使用，如以下示例所示：

```
CREATE TABLE CLIENT (
    ClientName   CHAR (30)   NOT NULL,
    Address1     CHAR (30),
    Address2     CHAR (30),
    City         CHAR (25),
    State        CHAR (2),
    PostalCode   CHAR (10),
    Phone        CHAR (13),
    Fax          CHAR (13),
    ContactPerson CHAR (30),
    UNIQUE (ClientName) );
```

### 域完整性

通常你无法保证数据库中的某个特定数据项是正确的，但可以确定该数据项是否有效。许多数据项只有有限数量的可能值。如果你输入的值不是可能值之一，那么该输入必定是错误。例如，美国有 50 个州，此外还有哥伦比亚特区、波多黎各和少数几个属地。这些地区中的每一个都有美国邮政服务认可的两个字符代码。如果你的数据库中有 State 列，你可以通过要求该列中的任何输入都必须是认可的两个字符代码之一来强制执行域完整性。如果操作员输入的代码不在有效代码列表中，则该输入违反了域完整性。如果你测试域完整性，可以拒绝接受任何导致此类违规的操作。

如果使用 INSERT 语句或 UPDATE 语句向表中添加新数据，则会出现域完整性问题。你可以在 CREATE TABLE 语句中使用该列之前，通过使用 CREATE DOMAIN 语句为列指定域，如以下示例所示，该示例创建了一个用于美国职业棒球大联盟球队的表：

```
CREATE DOMAIN LeagueDom CHAR (8)
    CHECK (VALUE IN ('American', 'National'));
CREATE TABLE TEAM (
    TeamName    CHAR (20)    NOT NULL,
    League      LeagueDom    NOT NULL
);
```

League 列的域仅包含两个有效值：American 和 National。除非你要添加的行的 League 列的值为 'American' 或 'National'，否则你的 DBMS 不允许你向 TEAM 表提交输入或更新。

### 参照完整性

即使你系统中的每个表都具有实体完整性和域完整性，你仍可能因为一个表与另一个表之间的关联方式不一致而出现问题。在大多数设计良好的多表数据库中，每个表都至少包含一个引用数据库中另一表列的列。这些引用对于维护数据库的整体完整性很重要。然而，相同的引用也使得更新异常成为可能。更新异常是指在更新数据库表中某一行的数据后可能出现的问题。接下来的几个部分将探讨一个典型示例，并建议如何处理它。

### 父表和子表之间的问题

表之间的关系通常不是双向的。一个表通常依赖于另一个表。例如，假设你有一个包含 CLIENT 表和 ORDERS 表的数据库。你可能会在客户下任何订单之前将其输入 CLIENT 表。但是，除非你已经在 CLIENT 表中为下该订单的客户创建了条目，否则你无法向 ORDERS 表输入订单。ORDERS 表依赖于 CLIENT 表。这种安排通常称为父子关系，其中 CLIENT 是父表，ORDERS 是子表。子表依赖于父表。

![](img/53aa434bb0522d8a751315156b105fa3_135_0.png)

通常，父表的主键是出现在子表中的一个列（或列组）。在子表中，该同一列（或列组）是外键。然而，请记住，外键不必是唯一的。

更新异常可能在父表和子表之间以多种方式出现。例如，一位客户搬走了，你想从数据库中删除她的信息。如果她已经下过一些订单（你已在 ORDERS 表中记录），那么从 CLIENT 表中删除她可能会带来问题。你会在 ORDERS（子）表中拥有记录，但在 CLIENT（父）表中没有相应的记录。如果你向子表添加记录而没有在父表中进行相应的添加，也可能出现类似问题。

![](img/53aa434bb0522d8a751315156b105fa3_136_0.png)

所有子表中的相应外键必须反映父表中某一行主键的任何更改；否则会导致更新异常。

### 级联删除 — 谨慎使用

你可以通过仔细控制更新过程来消除大多数参照完整性问题。在某些情况下，你必须将删除操作从父表级联到其子表。当你从父表中删除一行时，要级联删除，还必须删除其子表中所有外键与父表中已删除行的主键匹配的行。请看以下示例：

```
CREATE TABLE CLIENT (
ClientName    CHAR (30)    PRIMARY KEY,
Address1      CHAR (30),
Address2      CHAR (30),
City          CHAR (25)    NOT NULL,
State         CHAR (2),
PostalCode    CHAR (10),
Phone         CHAR (13),
Fax           CHAR (13),
ContactPerson CHAR (30)
);

CREATE TABLE TESTS (
TestName      CHAR (30)    PRIMARY KEY,
StandardCharge CHAR (30)
);

CREATE TABLE EMPLOYEE (
EmployeeName  CHAR (30)    PRIMARY KEY,
Address1      CHAR (30),
Address2      CHAR (30),
City          CHAR (25),
State         CHAR (2),
PostalCode    CHAR (10),
HomePhone     CHAR (13),
OfficeExtension CHAR (4),
HireDate      DATE,
JobClassification CHAR (10),
```

