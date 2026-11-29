

# ORDER BY 子句

SELECT
INTO
FROM
ON
WHERE
GROUP BY
HAVING
ORDER BY
USING;

**通用形式：**

ORDER BY 列|表达式|别名|位置 <ASC|DESC>
            <,列|表达式|别名|位置 <ASC|DESC>...>;

ORDER BY 子句用于对 SELECT 语句检索到的行进行排序。

ORDER BY 子句的准则如下：

-   子句中指定一个或多个表列；列不必包含在 SELECT 子句中即可添加到 ORDER BY 子句。
-   可以引用在 SELECT 子句中分配给列或表达式的别名。
-   可以使用对 SELECT 子句中列的位置引用，而不是使用列名、表达式名称或别名。
-   可以指定 ORDER BY 子句中列出的每个列或表达式的排序顺序为升序或降序。
-   默认排序顺序为升序。
-   可以设置 SORTSEQ 选项来控制排序。可以指定可用选项之一，例如 REVERSE、ASCII 和 SPANISH，或者用户可以使用 TRANTAB 过程创建自己的排序序列。

**提示：** 若要更改存储在原生 SAS 数据集中的表中的数据排序顺序，请选择以下任一章节：

-   使用 PROC SORT 语句中的 OUT 选项，使用相同的名称覆盖现有数据集。
-   使用包含 **ORDER BY** 子句的子查询创建一个新表。

```sql
CREATE TABLE <newtable> as
(SELECT * FROM <original table> ORDER BY <col1,
    col2...coln)
```

有关 CREATE TABLE 语句的更多信息，请参阅第 6 章“创建和管理表和视图”。

PROC SQL 查询结果并不总是按照表中存储的顺序返回。许多与存储和处理相关的因素可能会影响默认顺序。ORDER BY 子句允许您按一个或多个列或表达式对结果进行排序。下一个示例中的代码包含一个 SELECT 语句，该语句按 company 列的值对从 client 表返回的行进行排序。

```sql
LIBNAME   bluesky "C:\mydata\bluesky bookstore\";

SELECT    company "Company", phone "Phone",
          cont_fst "First Name", cont_lst "Last Name"
FROM      bluesky.client
ORDER BY company;
```

| 公司 | 电话 | 名 | 姓 |
|---|---|---|---|
| Chicago State University | 312-756-7890 | Holee | Davis |
| Cosmos 2000 | 33-14-362-1899 | Curtis | Jennings |
| Heffers Booksellers | 01223-568568 | Marge | Wallace |
| Heymann's | 49-30-8252573 | Gary | Smith |
| Lawrence Books | 604-261-3612 | Alan | Caston |
| National University of Singapore | 874-2339 | John | Clements |
| University of Adelaide | 61-8-8303-4402 | Emily | Baird |
| University of Texas | 512-495-4370 | Alice | Eagleton |

如果在 SELECT 子句中为列或表达式使用别名，则可以在 ORDER BY 子句中引用该别名。如果您引用的是复杂函数集合或数学计算的一部分，这特别有用。请注意，在下一个示例中，为每家公司联系人姓氏和名字的连接字符串创建了一个别名。ORDER BY 子句引用该别名，而不是原始的列名。

```sql
LIBNAME   bluesky "C:\mydata\bluesky bookstore\";

SELECT    company "Company", phone "Phone",
          cont_fst||cont_lst as name "Contact Name"
FROM      bluesky.client
ORDER BY name;
```

| 公司 | 电话 | 联系人 | 姓名 |
|---|---|---|---|
| Lawrence Books | 604-261-3612 | Alan | Caston |
| University of Texas | 512-495-4370 | Alice | Eagleton |
| Cosmos 2000 | 33-14-362-1899 | Curtis | Jennings |
| University of Adelaide | 61-8-8303-4402 | Emily | Baird |
| Heymann's | 49-30-8252573 | Gary | Smith |
| Chicago State University | 312-756-7890 | Holee | Davis |
| National University of Singapore | 874-2339 | John | Clements |
| Heffers Booksellers | 01223-568568 | Marge | Wallace |

**提示：** ORDER BY 子句在 SELECT 子句之后执行。因此，在处理 ORDER BY 子句时，SELECT 子句中指定的别名和列顺序是已知的。ORDER BY 子句中只能包含列名、别名或位置引用。

**注意：** 如果标签或标题用引号括起来，并在 ORDER BY 子句中引用它，则在处理期间会从 ORDER BY 子句中移除该标签。SAS 日志中会打印警告消息，但查询处理会继续。

**警告：** 至少一个非必需的排序列引用已从 ORDER BY 引用列表中移除。

ORDER BY 子句中的未加引号字符串，如果既不是别名也不是列名，将生成错误消息，并且查询处理停止。

或者，您可以按 SELECT 子句中的序数位置引用其中的列。下一个示例显示按连接的联系人名称排序；但现在该列是通过其在 SELECT 子句中的位置引用的。它将产生与前一个示例所示相同的结果。

```sas
LIBNAME bluesky "C:\\mydata\\bluesky bookstore\\";

SELECT company "Company", phone "Phone",
       cont_fst||cont_lst as name "Contact Name"
FROM bluesky.client
ORDER BY 3;
```

| 公司 | 电话 | 联系人 | 姓名 |
|---|---|---|---|
| Lawrence Books | 604-261-3612 | Alan | Caston |
| University of Texas | 512-495-4370 | Alice | Eagleton |
| Cosmos 2000 | 33-14-362-1899 | Curtis | Jennings |
| University of Adelaide | 61-8-8303-4402 | Emily | Baird |
| Heymann's | 49-30-8252573 | Gary | Smith |
| Chicago State University | 312-756-7890 | Holee | Davis |
| National University of Singapore | 874-2339 | John | Clements |
| Heffers Booksellers | 01223-568568 | Marge | Wallace |

**提示：** 虽然位置引用可以节省输入，但它可能是一个问题。对 SELECT 子句进行更改——添加列并重新定位它们——以微调报告并不罕见。大多数情况下，我都会忘记对 ORDER BY 子句进行相应的更改。

ORDER BY 子句中列出的列或表达式的数量不限，包括未列在 SELECT 子句中的列。如果未指定排序顺序，结果将按第一个列或表达式升序排序，然后按下一个列排序，依此类推，直到 ORDER BY 子句中列出的所有列都完成排序。

**提示：** 尽管按不存在的列对报告进行排序似乎违反直觉，但在处理交互式应用程序时可以提供额外的灵活性。例如，您可能希望允许用户查看和编辑今天做出的所有条目。查询可以按降序返回适当的行，从最新的交易开始。虽然使用了时间戳来检索和排序结果，但它不会显示在屏幕上。

也可以以不同的方式对 ORDER BY 子句中的每个列进行排序。下一个示例显示了一个复杂的 ORDER BY 子句。这里包含了几个列，每个列的排序方式都不同。排序序列可以描述如下：

1.  输出首先按订单日期降序排序。
2.  如果有多个客户在同一天下订单，则它们在报告中按升序列出。例如，在 2004 年 7 月 23 日，收到了来自四家客户的书籍订单。最小的客户编号出现在最前面，最大的客户编号出现在最后。
3.  如果单个客户在同一天下了多个订单，其订单在报告中按数量降序列出。例如，客户 2010 在 2004 年 4 月 12 日下了 2 个订单。客户购买的书籍数量从最高（1230 本书）到最低（700 本书）显示。

```sql
LIBNAME bluesky 'C:\\mydata\\bluesky bookstore\\';

SELECT    ord_date, clientno, prodcode, quantity
FROM      bluesky.orders
WHERE     ord_date > '01APR2004'd
ORDER BY  ord_date desc, clientno asc, quantity desc;
```

| ord_date | clientno | prodcode | quantity |
|---|---:|---:|---:|
| 23JUL04 | 3007 | 100601 | 590 |
| 23JUL04 | 5005 | 400102 | 1500 |
| 23JUL04 | 6090 | 400178 | 10 |
| 23JUL04 | 7008 | 500116 | 400 |
| 20JUL04 | 5005 | 500168 | 335 |
| 12JUN04 | 3007 | 200678 | 5000 |
| 12JUN04 | 6090 | 300289 | 30 |
| 12JUN04 | 8003 | 100340 | 20 |
| 07JUN04 | 2010 | 500127 | 324 |
| 12MAY04 | 3007 | 100890 | 260 |
| 11MAY04 | 4008 | 400345 | 25 |
| 05MAY04 | 2010 | 600125 | 600 |
| 12APR04 | 2010 | 400128 | 1230 |
| 12APR04 | 2010 | 200145 | 700 |
| 12APR04 | 5005 | 500238 | 200 |
| 12APR04 | 7008 | 600489 | 25 |
| 10APR04 | 6090 | 300456 | 55 |
| 08APR04 | 4008 | 200507 | 20 |

**提示：** 可以在 ORDER BY 子句中的每个列后添加 DESC 或 ASC 关键字，以将该列按降序或升序排序。

默认排序顺序为升序。因此，对于要按升序排序的列，无需在列后添加 ASC 关键字。在上面的示例中，仅为清晰起见，在 clientNo 列后指定了 ASC。

可以在 PROC SQL 语句或 OPTIONS 语句中指定 SORTSEQ 选项，以覆盖 ORDER BY 子句使用的默认排序序列。

