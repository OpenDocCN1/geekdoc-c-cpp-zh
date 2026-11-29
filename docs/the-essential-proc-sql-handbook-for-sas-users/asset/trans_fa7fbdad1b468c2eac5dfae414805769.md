
## 新订单表

| 产品代码 | 订单日期 | 订单数量 | 总销售额 | 货币 | 交付代码 | 客户编号 | 发票编号 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 100601 | 23JUL04 | 590 | $15,487.50 | EUR | EXP | 3007 | 041223-01 |
| 400102 | 23JUL04 | 1,500 | $82,500.00 | AUD | | 5005 | 041223-02 |
| 400178 | 23JUL04 | 10 | $657.50 | CAD | EXA | 6090 | 041223-03 |
| 600125 | 23JUL04 | 400 | $13,600.00 | SGD | UPS | 7008 | 041223-04 |
| 200145 | 23JUL04 | 700 | $39,375.00 | USD | EX2 | 2010 | 041223-05 |
| 500890 | 25JUL04 | 250 | $8,125.00 | EUR | EX2 | 3007 | 040725-01 |

## 当前订单 - 已更新

| 标题 | 订单日期 | 订单数量 | 总销售额 | 货币 | 汇率 | 交付 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 数学中的自由思考 快递邮件 | 23JUL04 | 590 | $15,487.50 | EUR | 0.8756 | |
| 计算机科学导论 2日快递运输 | 25JUL04 | 250 | $8,125.00 | EUR | 0.8756 | |
| 国家医学图书馆 航空快递 | 23JUL04 | 10 | $657.50 | CAD | 1.3518 | |
| 《大师》美国邮政服务 | 23JUL04 | 400 | $13,600.00 | SGD | 1.7671 | |
| 外太空科学 2日快递运输 | 23JUL04 | 700 | $39,375.00 | USD | 1.0000 | |

# 第7章

# 构建交互式应用程序

- 验证 SQL 语句 386
- 宏变量的使用 386
  - 为列出的每个宏变量指定单个值 387
  - 用单个宏变量存储一列中的所有值 391
  - 自动宏变量 404
- 用于用户输入的 SAS 组件语言（SCL）411
  - SCL 程序表单 412
- htmSQL 419
  - htmSQL 程序表单 420
  - 变量引用 428
- 字典表 435
  - 成员 438
  - 列 439
  - 表 442
  - 索引 446
  - Constraint_column_usage 447
- 综合运用 448

## 验证 SQL 语句

VALIDATE 选项可用于在不执行查询的情况下检查 SELECT 语句的语法。与语法相关的错误消息仅记录在 SAS 日志中；错误消息的具体性质因主机系统而异。

*一般形式：*

```
VALIDATE 
SELECT *statement*;
```

下面的示例展示了一个 VALIDATE SELECT 语句以及写入 SAS 日志的消息。

```
LIBNAME bluesky "C:\\mydata\\bluesky bookstore\\";
PROC SQL;

VALIDATE
SELECT      *
FROM        bluesky.orders
WHERE       totalsale between 50 and 1000;
```

SAS 日志：

```
NOTE: PROC SQL statement has valid syntax.
```

包含宏变量的 SQL SELECT 语句也可以使用 VALIDATE 语句进行调试。自动宏变量 SQLRC 会被设置为一个状态值，用于指示该语句是否成功。SQLRC 返回代码为 4（警告）或更小，表示程序将正确运行。返回代码为 8 表示严重错误，程序无法执行。有关 SQLRC 变量的更多信息将在下一节中提供。

## 宏变量的使用

SELECT 语句的 INTO 子句将查询执行过程中检索到的值赋给一个或多个宏变量。单个值或整列的内容都可以存储在宏变量中。

> **提示：** DATA 步中的 CALL SYMPUT 例程提供与 PROC SQL 中 INTO 子句相同的功能。

### 为列出的每个宏变量指定单个值

*一般形式：*

```
SELECT
column1 <, column2 ...>
INTO
:macro-variable1 <, macro-variable2 ... >
FROM
<table <alias> ;
```

**准则**

- INTO 子句中指定的每个宏变量都会被赋予一个值。如果 SELECT 语句返回多个值，则宏变量会被赋予第一个返回的值。
- 使用此格式可以指定任意数量的宏变量。
- 单值宏变量可以与其他形式的宏变量组合使用。
- SELECT 子句中的列或表达式数量必须与宏变量数量匹配，否则会生成警告。
- 默认情况下，在存储到宏变量之前不会删除前导和尾随空格。

下一个示例展示了一个 SELECT 语句，它基于 *orders* 表中的列值计算若干汇总统计量。这些统计值存储在一组宏变量中，随后可以传递给宏进行进一步处理。此查询会生成一个报告，便于检查宏变量值，不过除非添加额外选项，否则它不会报告宏变量值。请注意，可以向 SELECT 语句添加格式和标签；这不会影响宏变量赋值。

```
LIBNAME bluesky "C:\mydata\bluesky bookstore";
PROC SQL;
SELECT sum(totsale), sum(quantity) ,
mean(totsale/quantity) format= 6.2
INTO :bkskm , :bkamt , :bkprice
FROM bluesky.orders
WHERE ord_date between '01MAR2004'd and '30APR2004'd;
$put Total sales = &bkskm ;
$put Total quantity = &bkamt ;
$put Price per book = &bkprice;
```

SAS 日志：

```
1180 %put Total sales = &bksum;
Total sales = 118652.5
1181 %put Total quantity = &bkamnt;
Total quantity = 2975
1182 %put Price per book = &bkprice;
Price per book = 33.34
```

提示：%PUT 是一个常用的 SAS 语句，用于将注释和变量值写入日志。它在调试程序或在不生成报告的情况下检查值时特别有用。请注意，%PUT 语句中的消息字符串不包含在引号中。

可以在 %PUT 语句上指定 %TRIM 选项，以便在打印前删除宏变量中的尾随空格。

使用此格式赋值的宏变量只能被赋予一个值。在前面的示例中，SELECT 子句仅使用了汇总函数；因此，每个宏变量都会计算出一个值。如果 SELECT 语句检索到多行信息，则每个宏变量都会被赋予从表中检索到的第一行的值。

下一个示例包含一个与上一个示例类似的 SELECT 语句。但是，汇总函数已被移除。SAS 日志报告宏变量 bksum、bkamnt 和 bkprice 的值分别为 675、45 和 15.00。这些值取自 orders 表的第一行，如下面的第二个示例所示。

```
LIBNAME bluesky "C:\\mydata\\bluesky bookstore\\";
PROC SQL;

SELECT   totsale, quantity ,
         totsale/quantity as priceper format= 6.2
INTO     :bksum, :bkamnt, :bkprice
FROM     bluesky.orders
WHERE    ord_date between '01MAR2004'd and '30APR2004'd;

%put Total sales = %trim(&bksum) ;
%put Total quantity = %trim(&bkamnt) ;
%put Price per book = %trim(&bkprice) ;
```

SAS 日志：

```
556 %put Total sales = %trim(&bksm);      
Total sales = 675
557 %put Total quantity = %trim(&bkamt); 
Total quantity = 45
558 %put Price per book = %trim(&bkprice);
Price per book = 15.00
```

|    总销售额    |    数量    |   单价   |
| :--------------: | :------------: | :----------: |
|       675        |       45       |     15.00    |
|      11700       |      180       |     65.00    |
|      15312.5     |       350      |     43.75    |
|       1645       |       70       |     23.50    |
|       1250       |       100      |     12.50    |
|       1490       |       20       |     74.50    |
|       797.5      |       55       |     14.50    |
|       39375      |       700      |     56.25    |
|      41820       |      1230      |     34.00    |
|       4450       |       200      |     22.25    |
|       137.5      |       25       |      5.50    |

提示：在测试包含宏变量的查询时，最好不要为 SQL 过程使用 NOPRINT 选项。当 PRINT 生效时，SELECT 语句的结果会写入输出窗口。这样您可以轻松确认宏变量已被赋予正确的值。

### 宏变量的编号列表

通过编号列表，也可以在一次传递中将表中整列的值赋给一组宏变量。INTO 子句允许三种形式的编号列表：

1. 用连字符（-）两侧表示的宏变量范围
   - INTO :macro-variable1 - :macro-variablen <NOTRIM>
2. 用 THROUGH 关键字表示的宏变量范围
   - INTO :macro-variable1 THROUGH :macro-variablen <NOTRIM>

