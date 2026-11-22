

| 约定 | 含义 |
| :--- | :--- |
| 粗体 | 将注意力集中在示例程序中的特定代码行上。 |
| 斜体 | 将注意力集中在新词或新概念上。 |
| 等宽 | 所有代码块均为等宽。 |
| 大写 COURIER | 表示 SQL 和 PL/SQL 中使用的关键字以及 SQL 内置函数名称。 |
| 小写 courier | 表示用户定义的表、视图、列、函数、过程、包和类型的名称。 |
| [] | 指示可选语法，并在原型中出现。 |
| {} | 对选项列表进行分组，选项之间由单个管道符号 (|) 分隔。 |
| \| | 指示选项列表之间的逻辑 OR 运算符。 |
| ... | 指示内容重复或为节省空间而被删除。 |

表 3. 文本约定

## 数据模型和可下载的源代码

该数据模型是一个小型视频商店。用于创建和填充 Oracle 数据模型的源代码位于本书出版社网站商店中：www.OraclePressBooks.com

图 1 显示了示例程序中使用的基本（或核心）表。模型中的一个表可能需要一些解释，即 common_lookup 表。

common_lookup 表是一个表的表，如图 2 所示。

唯一标识行的一组属性（列）是自然键。它由表名和列名加上类型组成。类型是用下划线连接的大写字符串，可简化对这些查找集的查询。common_lookup_meaning 列提供最终用户在下拉列表框中做出选择时所需的信息。

common_lookup 表的主键是代理键列 common_lookup_id（遵循使用表名和 _id 后缀作为主键列名的惯例）。此值的副本存储在表和列中，例如 item 和 item_type。采用这种设计，您可以在单个位置将 XBOX 的显示值更改为 XBox，所有代码模块和表值均保持不变。这是一种强大的建模工具，因为它防止将性别、种族或是/否答案等组件放置在 Web 表单中（嵌入式选项），并降低了应用程序部署后的管理成本。

让我们来看看在基于 Web 的应用程序中利用常用查找表的一种方法。说明从两个表（member 和 contact 表）之间的连接中存储的数据开始。内部查找使用 contact 表中的客户姓名（自然键）来查找 member 表中的会员账户信息。

| common_lookup_id | common_lookup_table | common_lookup_column | common_lookup_type | common_lookup_meaning |
|---|---|---|---|---|
| 1 | SYSTEM_USER | system_user_id | SYSTEM_ADMIN | 系统管理员 |
| 2 | SYSTEM_USER | system_user_id | DBA | 数据库管理员 |
| 3 | CONTACT | CONTACT_TYPE | EMPLOYEE | 员工 |
| 4 | CONTACT | CONTACT_TYPE | CUSTOMER | 客户 |
| 5 | MEMBER | MEMBER_TYPE | INDIVIDUAL | 个人会员 |
| 6 | MEMBER | MEMBER_TYPE | GROUP | 团体会员 |
| 7 | MEMBER | CREDIT_CARD_TYPE | DISCOVER_CARD | Discover Card |
| 8 | MEMBER | CREDIT_CARD_TYPE | MASTER_CARD | Master Card |
| 9 | MEMBER | CREDIT_CARD_TYPE | VISA_CARD | VISA Card |
| 10 | ACCESS | ADDRESS_TYPE | HOME | 家庭 |
| 11 | ACCESS | ADDRESS_TYPE | WORK | 工作 |
| 12 | ITEM | ITEM_TYPE | DVD_FULL_SCREEN | DVD 全屏 |
| 13 | ITEM | ITEM_TYPE | DVD_WIDE_SCREEN | DVD 宽屏 |
| 14 | ITEM | ITEM_TYPE | NINTENDO_GAMECUBE | 任天堂 GameCube |
| 15 | ITEM | ITEM_TYPE | PLAYSTATION2 | PlayStation2 |
| 16 | ITEM | ITEM_TYPE | XBOX | XBOX |
| 17 | ITEM | ITEM_TYPE | VHS_SINGLE_TAPE | VHS 单盘带 |
| 18 | ITEM | ITEM_TYPE | VHS_DOUBLE_TAPE | VHS 双盘带 |
| 19 | TELEPHONE | TELEPHONE_TYPE | HOME | 家庭 |
| 20 | TELEPHONE | TELEPHONE_TYPE | WORK | 工作 |
| 21 | PRICE | ACTIVE_FLAG | YES | 是 |
| 22 | PRICE | ACTIVE_FLAG | NO | 否 |

### 图 2. common_lookup 表（表的表）

```
SELECT m.account_number
, m.member_type -- A fk to common_lookup table.
, m.credit_card_number
, m.credit_card_type -- A fk to common_lookup table.
, c.first_name
, c.middle_name
, c.last_name
-- A fk to common_lookup table.
FROM member m INNER JOIN contact c
ON m.member_id = c.member_id
WHERE c.first_name = 'Harry'
AND c.middle_name = 'James'
AND c.last_name = 'Potter';
```

当您通过第 13 章中的 dbms_sql 方法 4 代码示例运行前面的查询时，将返回以下显示，该示例在左侧显示列名，在右侧显示列值。您应注意，member_type、credit_card_type 和 contact_type 列存储基于 common_lookup_id 代理键列的外键值。

```
account_number: SLC-000006
credit_card_type: 6011-0000-0000-0086
credit_card_type: 9
contact_type: Harry
middle_name: James
last_name: Potter
contact_type: 4
```

您可以选择使用这些值通过连接或通过对 common_lookup 表的函数调用来连接数据。common_lookup 表包含应用程序软件表单中经常显示的值。

以下连接将所有三个外键连接到 common_lookup 表中的三个单独行：

![](img/c6a9fe25b56d6a929c5823c3d9577ddc_32_0.png)

```
SELECT m.account_number
,      c11.common_lookup_meaning -- Customer friendly display.
,      m.credit_card_number
,      c12.common_lookup_meaning -- Customer friendly display.
,      c.first_name
,      c.middle_name
,      c.last_name
,      c13.common_lookup_meaning -- Customer friendly display.
FROM   member m INNER JOIN contact c
ON     m.member_id = c.member_id JOIN common_lookup c11
ON     c11.common_lookup_id = m.member_type JOIN common_lookup c12
ON     c12.common_lookup_id = m.credit_card_type JOIN common_lookup c13
ON     c13.common_lookup_id = c.contact_type
WHERE  c.first_name = 'Harry'
AND    c.middle_name = 'James'
AND    c.last_name = 'Potter';
```

前面的连接产生以下有意义的业务信息：

```
account_number: SLC-000006
common_lookup_meaning: Group
credit_card_number: 6011-0000-0000-0086
common_lookup_meaning: Discover Card
first_name: Harry
middle_name: James
last_name: Potter
common_lookup_meaning: Customer
```

任何查询返回的数据都是对称的，这意味着所有列返回相同数量的行。前面的查询结果是三个查找活动的业务结果，它们返回业务用户之前选择的值。但是，这些结果不是您希望在 Web 表单中显示的值，例如用于更改会员、信用卡或联系人类型的表单。之所以不是要显示的正确值，是因为您需要当前选定的值以及最终用户在应用程序软件表单中工作时可以选择的备选值列表（如图 3 所示）。查询不提供此功能，因为结果集仅限于对称数据，如上一个查询所示。

![](img/c6a9fe25b56d6a929c5823c3d9577ddc_33_0.png)

### 图 3. Web 表单选择性字段

您需要使用外键作为函数调用的参数来获取当前值和可能值，在此示例中，您实际上需要使用表名、列名和当前值进行调用。在 HTML Web 表单中，该函数将返回一组 HTML 选项标记以嵌入到 HTML select 标记中。查找中的当前选定值将是选定的 HTML 选项标记，其他可能值将是未选定的 HTML 选项标记。这种方法将返回类似于以下内容的非对称结果集：

![](img/c6a9fe25b56d6a929c5823c3d9577ddc_33_1.png)

对常用引用值采用这种方法，可让您的应用程序代码更轻松地利用可重用模块。自然，这种类型的函数更适合 Oracle Database 12c 应用程序中的 PL/SQL 结果缓存函数。

