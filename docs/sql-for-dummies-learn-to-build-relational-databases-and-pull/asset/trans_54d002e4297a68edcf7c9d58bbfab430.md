

此权限允许任何有权访问系统（PUBLIC）的人查看 PRODUCT 表的内容。

![](img/53aa434bb0522d8a751315156b105fa3_318_0.png)

此语句可能很危险。PRODUCT 表中的列可能包含不是所有人都应该看到的信息，例如 CostOfGoods。要在提供大部分信息访问权限的同时限制对敏感信息的访问，请在表上定义一个不包含敏感列的视图。然后在视图而非基表上授予 SELECT 权限。以下示例显示了此过程的语法：

```
CREATE VIEW MERCHANDISE AS
SELECT Model, ProdName, ProdDesc, ListPrice
FROM PRODUCT ;
GRANT SELECT
ON MERCHANDISE
TO PUBLIC ;
```

使用 MERCHANDISE 视图，公众无法看到 PRODUCT 表的 CostOfGoods 列或任何其他列。公众只能看到 CREATE VIEW 语句中列出的四个列。

## 修改表数据

在任何活跃的组织中，表数据会随时间变化。您需要授予某些人员进行更改的权利和权力，同时也要阻止其他人这样做。要授予诸如更新之类的更改权限，请遵循以下示例：

```
GRANT UPDATE (BonusPct)
ON BONUSRATE
TO SalesMgr ;
```

销售经理可以根据市场条件的变化调整销售人员获得的奖金率（BonusPct 列）。但是，销售经理无法修改定义奖金计划中每个步骤范围的 MinAmount 和 MaxAmount 列中的值。要启用对所有列的更新，您必须指定所有列名或不指定任何列名，如以下示例所示：

```
GRANT UPDATE
ON BONUSRATE
TO VPSales ;
```

## 从表中删除过时行

客户可能倒闭或出于其他原因停止购买产品。员工可能辞职、退休、被解雇或去世。产品可能过时。生活还在继续，过去跟踪过的事物可能不再重要。有人需要从表中删除过时记录。您希望仔细控制谁可以删除哪些记录。监管此类权限也是 GRANT 语句的另一项工作，如以下示例所示：

```
GRANT DELETE
ON EMPLOYEE
TO PersonnelMgr ;
```

人事经理可以从 EMPLOYEE 表中删除记录。DBA 和 EMPLOYEE 表所有者（很可能也是 DBA）也可以。其他人无法删除人事记录（除非另一条 GRANT 语句赋予该人员这样做的权限）。

## 引用相关表

如果一个表将第二个表的主键作为外键包含在内，则第二个表中的信息对第一个表的用户可用。这种情况可能会创建一个危险的后门，未经授权的用户可以通过该后门提取机密信息。在这种情况下，用户不需要访问表的权限就可以发现其内容的信息。如果用户拥有引用目标表的表的访问权限，这些权限通常还允许用户访问目标表。

例如，假设表 LAYOFF_LIST 包含下个月将被解雇的员工姓名。只有授权管理层才能 SELECT 访问该表。但是，未经授权的员工推断出该表的主键是 EmpID。该员工随后创建了一个新表 SNOOP，该表将 EmpID 作为外键，使他能够偷看 LAYOFF_LIST。（我在第 5 章中描述了如何使用 REFERENCES 子句创建外键。这是每个系统管理员都应该知道如何使用——以及如何识别的技术列表中排名靠前的技术。）以下是创建该偷窥表的代码：

```
CREATE TABLE SNOOP
(EmpID INTEGER REFERENCES LAYOFF_LIST) ;
```

现在，该员工只需尝试将所有员工 ID 号对应的行插入 SNOOP 即可。该表只接受解雇名单上员工的插入。所有被拒绝的插入都是针对不在名单上的员工。

并非全都失去了。您不会面临泄露所有想要保密的私有数据的风险。SQL 的最新版本通过要求特权用户显式授予其他用户任何引用权限来防止这种安全漏洞，如以下示例所示：

```
GRANT REFERENCES (EmpID)
ON LAYOFF_LIST
TO PERSONNEL_CLERK ;
```

您可能需要检查您的 DBMS 是否具有此更新功能。

## 使用域

域、字符集、排序规则和翻译也会影响安全问题。您必须密切关注所有这些内容——特别是创建的域——以避免它们被用来破坏您的安全措施。

您可以定义一个涵盖一组列的域。这样做时，您希望所有这些列都具有相同的类型并共享相同的约束。您在 CREATE DOMAIN 语句中创建的列继承域的类型和约束。如果需要，您可以为特定列覆盖这些特性，但域提供了一种方便的方式，可以用单个声明将许多特性应用于多个列。

如果您有多个包含具有相似特性的列的表，域非常有用。例如，您的业务数据库可能由多个表组成，每个表都包含一个 Price 列，该列应具有 DECIMAL(10,2) 类型，且值不能为负且不大于 10,000。在创建包含这些列的表之前，请创建一个指定列特性的域，如下所示：

```
CREATE DOMAIN PriceTypeDomain DECIMAL (10,2)
CHECK (Price >= 0 AND Price <= 10000) ;
```

也许您在多个表中使用 ProductCode 标识产品，其类型始终为 CHAR (5)，第一个字符为 X、C 或 H，最后一个字符为 9 或 0。您也可以为这些列创建域，如以下示例所示：

```
CREATE DOMAIN ProductCodeDomain CHAR (5)
CHECK (SUBSTR (VALUE, 1, 1) IN ('X', 'C', 'H')
AND SUBSTR (VALUE, 5, 1) IN (9, 0) ) ;
```

域已就绪，您现在可以继续创建表，如下所示：

```
CREATE TABLE PRODUCT (
    ProductCode    ProductDomain,
    ProductName    CHAR(30),
    Price          PriceTypeDomain );
```

如前所述，对于其他 ISO/IEC 标准 SQL 功能，没有 DBMS 产品支持所有功能。CREATE DOMAIN 是一种不被普遍支持的功能。Sybase 的 iAnywhere DBMS 支持它，PostgreSQL 也是如此，但 Oracle 11g 和 SQL Server 2012 不支持。

在表定义中，不要为 ProductCode 和 Price 提供数据类型，而是指定相应的域。此操作为这些列提供正确的类型，并应用您在 CREATE DOMAIN 语句中指定的约束。

使用域时，您会使数据库面临某些安全影响。如果其他人想要使用您创建的域——会造成问题吗？是的。如果有人创建了一个具有 PriceTypeDomain 域的表列呢？该人员可以向该列分配越来越大的值，直到它拒绝某个值。通过这样做，用户可以确定您在 CREATE DOMAIN 语句的 CHECK 子句中指定的 PriceType 上限。如果您认为该上限是敏感信息，您不希望任何人都知道 PriceTypeDomain。为了在这种情况下保护表，SQL 仅允许域所有者明确授予权限的人使用域。因此，只有域所有者（以及 DBA）可以授予此类权限。在您认为这样做安全之后，您可以使用类似以下示例所示的语句授予用户权限：

```
GRANT USAGE ON DOMAIN PriceType TO SalesMgr ;
```

如果删除域，可能会出现不同的安全问题。如果尝试删除域，包含按域定义的列的表会引起问题。您可能需要先删除所有此类表。或者，您可能发现自己无法删除域。域删除的处理方式可能因实现而异。iAnywhere 可能以一种方式处理，而 PostgreSQL 可能以另一种方式处理。无论如何，您可能希望限制谁可以删除域。同样的规则也适用于字符集、排序规则和翻译。

## 导致执行 SQL 语句

有时，一个 SQL 语句的执行会触发另一个 SQL 语句甚至一组语句的执行。SQL 支持触发器。

