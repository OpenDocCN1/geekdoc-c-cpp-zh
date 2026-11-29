

```
prodcode=&{&prodcode},
price=&{&price}
{/sql}

/*---------------------------------------*/
/* set up an error section which executes if the INSERT
/* statement fails
/*---------------------------------------*/

{error}
<b>添加失败。
</b>
{/error}

/*---------------------------------------*/
/* set up a success section which executes if the INSERT statement
/* succeeds
/*---------------------------------------*/

{success}
<b>已为“{$title}”添加条目
</b>
{/success}

{/update}
/*---------------------------------------*/
/* end the update section
/*---------------------------------------*/

</body>
</html>
```

## SQL 部分

UPDATE 部分可以发出 SQL 数据操作语句，包括 ALTER、CREATE、DELETE、DROP、INSERT 和 UPDATE 语句。INSERT 和 UPDATE 语句可以包含具体值，也可以包含变量引用。此外，所有语句都可以包含变量引用，用于替代列名和表名。

**提示：** 通过在 htmSQL 配置文件中指定 READONLY 选项，可以禁用更新操作。

## ERROR 部分

ERROR 部分包含一个或多个在 UPDATE 部分的 SQL 语句失败时处理的步骤。失败由非零返回代码指示。

提示：当遇到非零返回代码时处理的该部分由 sql 指令上设置的 EMPTY 选项控制。此选项的默认设置为“error”，如果遇到失败，处理将转移到 ERROR 部分。如果 empty 选项设置为“success”，如果遇到失败，处理将转移到 SUCCESS 部分。

## SUCCESS 部分

SUCCESS 部分包含一个或多个在 UPDATE 部分的 SQL 语句成功时处理的步骤。成功由返回代码 0 指示。

## 变量引用

包含在查询部分和更新部分中的 SQL 语句可以使用变量引用替代列名。在 SQL 语句传递给 SAS/SHARE 服务器处理之前，会解析所有变量引用。

在下图中，用户输入要添加到 Bluesky Publishing 库存表中的新书的具体信息。当按下 ADD 按钮时，这些值将被传递给前例中显示的 add.hsql 文件，解析 UPDATE 部分中包含的每个变量引用。

![](img/7f8c1489153dfbbd285318e55a852e80_439_0.png)

用于生成上述表单的 htmSQL 输入文件包含在下一个示例中。请注意，此文件包含单个 QUERY 部分，其中包括多个 SQL 部分。SQL 语句提供下拉框的值列表，与标题、作者、类别和重印值相关。作者和标题下拉框仅提供信息，并为用户提供库存表中当前标题和作者的列表。类别和重印下拉框允许用户从列表中为每个项目选择分配的值。

```html
{*----------------------------------------------------------------------*}
{* File name:    ENTER.HSQL                                              *}
{* Description: this htmSQL input file collects the information          *}
{* required to add a new book to the stock table.  The                  *}
{* information here is passed to the add.hsql                           *}
{* file for processing.                                                 *}
{*----------------------------------------------------------------------*}

<html>

<head>
  <title>Bluesky Publishing Company</title>
  <script language="JavaScript" type="text/javascript"
src="/lib/global.js"></script>
</head>

<body bgcolor="white">

{*----------------------------------------------------------------------*}
{* If the ADD button is pressed, the add.hsql file will be              *}
{* processed using the values entered in the form.                      *}
{*----------------------------------------------------------------------*}

<h1>添加新库存</h1>
<p>
<p>

<form action="add.hsql" method="post">

{*----------------------------------------------------------------------*}
{* Start a query section                                                *}
{*----------------------------------------------------------------------*}

{query server="susieq:5010"}

<p>
<left>

<table border="5">

<tr align="left">
    <th> 输入新标题</th>
</tr>

<td align="left">

    <input name="title" size="80" value="">

</td>

(*----------------------------------------------------------------------*)
(* use a query to select all current titles in the stock table          *)
(* and add them to the drop down list for viewing                       *)
(*----------------------------------------------------------------------*)

<td align="left">

{sql}

    SELECT distinct title  as sel
    FROM bluesky.stock
{/sql}

<select name="titles" size="1">
    <option value="" size="100" selected>-    当前标题    -
    {eachrow}
    <option>{&sel}
    {/eachrow}
</select> <br><p>
</td>
</table>

<p>
<p>
<p>

(*----------------------------------------------------------------------*)
(* Create a table for the author names and apply headings               *)
(*----------------------------------------------------------------------*)
<table border="5">

<!-- column headings -->

<tr align="left">
	<th>作者名</th>
	<th>作者姓</th>
</tr>

<td align "left">
	<input name="auth_fst" size="40" value="">
</td>
<td align "left">
	<input name="auth_lst" size="40" value="">
</td>

{/*------------------------------------------*/}
{/* use a query to select all current authors in the stock table  */}
{/* and add them to the drop down list for viewing  */}
{/*------------------------------------------*/}

<td align "left">

{sql}
SELECT distinct (auth_lst||', '||auth_fst) as sel
FROM bluesky.stock
ORDER BY auth_lst, auth_fst
{/sql}

<select name="authors" size="1">
	<option value="" size="40" selected>-> 当前作者 - {eachrow}
	<option >{$sel}
	[/eachrow]
</select> <br><p>

</td>
</table>

{/*------------------------------------------*/}
{/* Create a table for the ISBN & Publication year.  Apply a  */}
{/* heading to each.  */}
{/*------------------------------------------*/}
<p>
<p>
<p>
<p>

<table border="5">

<!-- column headings -->

<tr align="left">
    <th>ISBN</th>
    <th>出版年份</th>
</tr>

<tr>
    <td align="left">
        <input name="isbn" size="60" value=""><br>
    </td>

    <td align="right">
        <input name="yrpubl" size="10" value="">
    </td>
</table>
<p>
<p>
<p>

(*-----------------------------------------------------------------*)
(* Create a table for the Product Code, Stock Printed, Price,      *)
(* Category and reprint cutoff. Apply headings to each text        *)
(* box and drop down box                                           *)
(*-----------------------------------------------------------------*)
<table border="5">

<tr align="left">
    <th>产品代码</th>
    <th>初始印制库存</th>
    <th>价格</th>
    <th>类别</th>
    <th>重印截止日期</th>
</tr>

<td align="left">
    <input name="prodcode" size="20" ><br>
</td>

<td align="left">
    <input name="stock" size="20" ><br>
</td>

<td align "right">
    <input name="price" size="20" ><br>
</td>

{*---------------------------------------------------------------------*}
{* use a query to populate the drop down category list                  *}
{*---------------------------------------------------------------------*}

<td align "left">
    {sql}
        SELECT distinct category as sel
        FROM bluesky.stock
        ORDER BY category
    {/sql}
    <select name="category" size="1">
    <option value="" selected>- 请选择一项 -

    {eachrow}
        <option >{&sel}
    {/eachrow}

    </select> <br><p>
</td>

{*---------------------------------------------------------------------*}
{* use a query to populate the drop down reprint list                   *}
{*---------------------------------------------------------------------*}
<td align "left">
    {sql}
        SELECT reprint as sel
        FROM bluesky.reprint
        ORDER BY reprint
    {/sql}

    <select name="reprint"  size="1">
    <option value="" selected>- 请选择一项 -

    {eachrow}
        <option >{&sel}
    {/eachrow}

    </select> <br><p>

</td>
</tr>
</table>
```

