

## DBMaster

DBMASTER 选项被设置为某个表的名称，当 SQL 语句包含来自两个不同数据库的表之间的连接时，SAS 会将该表视为主表。通常，这是两个表中较大的那个。

在下一个示例中，上一个示例中的 SELECT 语句被修改，将两个表中较大的 orders 表指定为连接操作中的主表。

```sql
PROC SQL;

LIBNAME orablue ORACLE
        user=scott password=tiger path=master schema=bluesky;

LIBNAME sqlsrvr ODBC
        datasrc='bluesky' user=wayne password=john;

SELECT o.ord_date, o.totsale, o.clientno, a.city
FROM orablue.orders (dbmaster=yes
     sasdatefmt=(ord_date='date9.')) o,
     sqlsrvr.address a
WHERE o.clientno = a.clientno;
```

**提示：** 当在 FROM 子句中为同一个表设置了多个选项时，它们会出现在括号中，并以空格分隔。

## DBSLICE 和 DBSLICEPARM

DBSLICE 和 DBSLICEPARM 选项与多线程读取相关。由用户设计的、用于为多线程读取生成合适查询组件或分区的 WHERE 子句被设置为 DBSLICE 选项。DBSLICEPARM 选项控制多线程读取的范围和线程数量。

在下一个示例中，DBSLICE 选项用于按订单日期（ord_date）列对 Oracle 数据库中的 *orders* 表进行分区。用于指定 DBSLICE 条件的日期格式因数据库而异。对于提供的每个条件，都会创建 *orders* 表的一个新切片，并且每个切片都由一个单独的线程处理。

```sql
LIBNAME orablue ORACLE
user=scott password=tiger path=master schema=bluesky;
SELECT stock.prodcode "Product Code" format=$15.,
stock.auth_lst "Author" format=$15.,
avg(orders.quantity) as nqty
"Average Quantity" format=comma.,
avg(stock.price) as mprice "Average Price" format=
comma10.2,
sum(orders.quantity*stock.price) as smprice
"Quantity * Price" format= comma10.2
FROM orablue.orders
(DBSLICE='"ord_date<'01-JAN-04'"*ord_date>='01-JAN-04"'),
orablue.stock
WHERE orders.prodcode = stock.prodcode
GROUP BY stock.prodcode, stock.auth_lst;
ORDER BY stock.auth_lst;
```

**提示：** 这些选项仅适用于 DB2 UNIX/PC、ODBC、Oracle、Sybase 和 Teradata。

![](img/7f8c1489153dfbbd285318e55a852e80_480_0.png)

## 附录 A

### Bluesky 出版公司表

### Address（地址）

### 描述

*address* 表包含每个客户的详细地址。每个客户在该表中允许拥有多个地址。因此，表中的一行由客户编号（CLIENTNO）和地址（ADDRESS）的组合唯一标识。

### 列

| 列名 | 数据类型 | 描述 | 关联表 |
| :--- | :--- | :--- | :--- |
| CLIENTNO | 数值 | 客户编号 | CLIENT, ORDERS, ORDER_2001_2002 |
| ADDRESS | 字符 | 街道地址 | |
| CITY | 字符 | 城市 | |
| STATE | 字符 | 州或省 | |
| ZIP_POST | 字符 | 邮政编码 | |
| COUNTRY | 字符 | 国家 | |
| EMAIL | 字符 | 电子邮件地址 | |

### 表内容

| clientNo | address | city | state | ZIP_post | country | email |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1001 | 6015 Pine Street | Austin | TX | 77703-1232 | USA | eagleton@usa.com |
| 2010 | 951 South King Drive | Chicago | IL | 60628 | USA | Hdavis@cat.org |
| 3007 | 200 Trinity St. | Cambridge | | CB23NG | UK | allace@nimedya.net |
| 4008 | 6D Lor Ampas | Singapore | | 328781 | Singapore | cléments@biz.comp |
| 5005 | 102S North Terrace | Adelaide | | 5005 | Australia | ebaïrd@cod.people |
| 6090 | Fierninestr. 270 | Berlin | | 12163 | Germany | g_smith@home.com |
| 7008 | 190 rue de l'Arc de Triumphé | Paris | | 75017 | France | cjennings@medien.print |
| 8003 | 359 T 41st at Dunbar | Vancouver | BC | V5K2C3 | Canada | acaston@usa.com |

### Client（客户）

### 描述

*client* 表包含每个客户的联系信息。单个客户可能有多个联系人。因此，表中的一行由客户编号（CLIENTNO）、姓（LST_NAME）和名（FST_NAME）的组合唯一标识。

### 列

| 列名 | 数据类型 | 描述 | 关联表 |
|---|---|---|---|
| CLIENTNO | 数值 | 客户编号 | ADDRESS, ORDERS, ORDER_2001_2002 |
| COMPANY | 字符 | 客户公司 | |
| CONT_FST | 字符 | 联系人的名 | |
| CONT_LST | 字符 | 联系人的姓 | |
| DEPT | 字符 | 联系人所在部门 | |
| PHONE | 字符 | 联系人的电话号码，含区号 | |
| FAX | 字符 | 联系人的传真号码，含区号 | |

### 表内容

| clientNo | company | cont_fst | cont_lst | dept | phone | fax |
|---|---|---|---|---|---|---|
| 1001 | University of Texas | Alice | Eagleton | Administrative | 512-495-4370 | 512-495-4374 |
| 2010 | Chicago State University | Holee | Davis | Marketing | 312-756-7890 | |
| 3007 | Heffers Booksellers | Margo | Wallace | Sales | 01223-568568 | 01223-354936 |
| 4008 | National University of Singapore | John | Clements | Administrative | 874-2339 | |
| 5005 | University of Adelaide | Emily | Baird | Information technology | 61-8-8303-4402 | 61-8-8830-4405 |
| 6090 | Heymann's | Gary | Smith | marketing | 49-30-8252573 | 49-30-8242690 |
| 7008 | Cosmos 2000 | Curtis | Jennings | Information technology | 33-14-362-1899 | 33-14-352-1929 |
| 8003 | Lawrence Books | Alan | Caston | Information technology | 604-261-3612 | 604-261-3756 |

### Currency（货币）

### 描述

*currency* 表包含美元与其他货币之间的历史汇率。对于每种货币，表中存储的是某个月的平均汇率。表中的每一行由货币（*CURRENCY*）和日期（*CUR_DATE*）唯一标识。

### 列

| 列名 | 数据类型 | 描述 | 关联表 |
|---|---|---|---|
| CURRENCY | 字符（长度 3） | 货币类型 | ORDERS, ORDER_2001_2002 |
| CUR_DATE | 日期 | 货币汇率的日期 | |
| EXCHRATE | 数值 | 货币汇率 | |

### 表内容

| currency | cur_date | exchRate | currency | cur_date | exchRate | currency | cur_date | exchRate |
|---|---|---|---|---|---|---|---|---|
| USD | 1-Jan-03 | 1 | USD | 1-Aug-03 | 1 | USD | 1-Mar-04 | 1 |
| EUR | 1-Jan-03 | 0.94160 | EUR | 1-Aug-03 | 0.89678 | EUR | 1-Mar-04 | 0.81540 |
| SGD | 1-Jan-03 | 1.73628 | SGD | 1-Aug-03 | 1.75323 | SGD | 1-Mar-04 | 1.70165 |
| AUD | 1-Jan-03 | 1.71592 | AUD | 1-Aug-03 | 1.53413 | AUD | 1-Mar-04 | 1.33446 |
| CAD | 1-Jan-03 | 1.54145 | CAD | 1-Aug-03 | 1.39553 | CAD | 1-Mar-04 | 1.32894 |
| USD | 1-Feb-03 | 1 | USD | 1-Sep-03 | 1 | USD | 1-Apr-04 | 1 |
| EUR | 1-Feb-03 | 0.92726 | EUR | 1-Sep-03 | 0.88925 | EUR | 1-Apr-04 | 0.83267 |
| SGD | 1-Feb-03 | 1.74514 | SGD | 1-Sep-03 | 1.74698 | SGD | 1-Apr-04 | 1.68325 |
| AUD | 1-Feb-03 | 1.67930 | AUD | 1-Sep-03 | 1.51142 | AUD | 1-Apr-04 | 1.33851 |
| CAD | 1-Feb-03 | 1.51215 | CAD | 1-Sep-03 | 1.36443 | CAD | 1-Apr-04 | 1.33898 |
| USD | 1-Mar-03 | 1 | USD | 1-Oct-03 | 1 | USD | 1-May-04 | 1 |
| GBP | 1-Mar-03 | 0.92637 | EUR | 1-Oct-03 | 0.85461 | EUR | 1-May-04 | 0.83349 |
| SGD | 1-Mar-03 | 1.75611 | SGD | 1-Oct-03 | 1.73361 | SGD | 1-May-04 | 1.71124 |
| AUD | 1-Mar-03 | 1.66290 | AUD | 1-Oct-03 | 1.44498 | AUD | 1-May-04 | 1.41819 |
| CAD | 1-Mar-03 | 1.47608 | CAD | 1-Oct-03 | 1.32373 | CAD | 1-May-04 | 1.37745 |
| USD | 1-Apr-03 | 1 | USD | 1-Nov-03 | 1 | USD | 1-Jun-04 | 1 |
| EUR | 1-Apr-03 | 0.92075 | EUR | 1-Nov-03 | 0.85405 | EUR | 1-Jun-04 | 0.82327 |
| SGD | 1-Apr-03 | 1.77712 | SGD | 1-Nov-03 | 1.72961 | SGD | 1-Jun-04 | 1.71305 |
| AUD | 1-Apr-03 | 1.63977 | AUD | 1-Nov-03 | 1.39728 | AUD | 1-Jun-04 | 1.43931 |
| CAD | 1-Apr-03 | 1.45820 | CAD | 1-Nov-03 | 1.31250 | CAD | 1-Jun-04 | 1.36025 |
| USD | 1-May-03 | 1 | USD | 1-Dec-03 | 1 | USD | 1-Jul-04 | 1 |
| EUR | 1-May-03 | 0.86563 | EUR | 1-Dec-03 | 0.81372 | EUR | 1-Jul-04 | 0.81557 |

