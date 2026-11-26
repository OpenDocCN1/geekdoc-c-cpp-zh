

```
data view=company.newdata;
describe;
run;
```

现在来看看如何使用 DATA 步骤视图。

## 创建和引用 SAS DATA 步骤视图

要成功使用 DATA 步骤视图，您需要了解创建和引用视图时会发生什么。

当您创建 DATA 步骤视图时，

- DATA 步骤会被部分编译
- 中间代码以 VIEW 成员类型存储在指定的 SAS 库中。

![](img/ea7716ce68438c0a4e0a9f5fa8354f08_771_0.png)

引用 DATA 步骤视图的方式与引用数据文件相同。在后续的 DATA 或 PROC 步骤中引用该视图时，

- 编译器解析中间代码并为主机环境生成可执行代码
- 生成的代码会在 DATA 或 PROC 步骤请求观测值时执行。

![](img/ea7716ce68438c0a4e0a9f5fa8354f08_771_1.png)

您可以像使用任何其他 SAS 数据集一样使用 DATA 步骤视图，但例外情况是，除非在非常特定的情况下，否则不能写入视图。另外，请记住，SAS 数据视图在每次使用时都会从其源文件读取数据，因此如果它正在访问的数据发生更改，视图也会随之更改。同样，如果视图访问的数据结构发生更改，您可能需要修改视图以应对此更改。

注意：在 SAS 9.1 中，OBSUBF= 数据集选项使您能够指定一次从源数据中读取 DATA 步骤视图的多少个观测值。视图缓冲区的默认大小为 32K，这意味着一次可以读入视图缓冲区的观测值数量取决于观测值长度。

如果观测值长度大于 32K，则一次只能将一个观测值读入缓冲区。

请记住，尽管数据视图节省了数据存储空间，但处理它们可能比处理数据文件需要更多的资源。请看几种使用数据视图可能会对处理效率产生不利影响的情况。

### 在一个程序中多次引用数据视图

SAS 每次引用视图时都会执行它，即使是在同一个程序中也是如此。因此，如果数据在一个程序中被多次使用，创建和引用临时 SAS 数据文件比创建和引用视图更高效。

### 示例

与其在程序的每个步骤中引用数据视图，不如在程序开头添加一个 DATA 步骤来创建临时数据文件并将数据视图读入其中。然后，您可以在后续的每个步骤中引用临时数据集。通过在每个 PROC 步骤中引用临时数据文件而不是数据视图，您可以使 SAS 只执行一次数据视图，而不是三次。

将数据提取到临时数据文件是个好主意还有其他原因。假设您提交了这段代码并且运行时间很长。如果在您的代码运行时有人更改了平面文件，除非您在提交 PROC PRINT、PROC FREQ 和 PROC MEANS 步骤之前创建了 SAS 数据文件，并在程序中使用该数据文件，否则您将得到不一致的结果。

### 在数据视图中多次遍历数据

当将 SAS 数据视图与需要多次遍历数据的过程一起使用时，性能会下降。当请求多次遍历时，视图必须构建一个缓存（称为溢出文件），其中包含所有生成的观测值。然后，SAS 在多次遍历数据的每次遍历中都读取溢出文件中的数据，以确保后续遍历读取的数据与之前遍历读取的数据相同。

例如，PRINT 语句的 UNIFORM 选项通过确定特定变量的最长值，使所有列从一页到另一页保持一致。为此，SAS 必须对数据进行两次遍历：一次遍历以查找数据中的最长值，另一次遍历以打印数据。如果使用 UNIFORM 选项打印数据视图，SAS 在从视图生成观测值时会创建一个溢出文件。然后，SAS 对溢出文件中的观测值进行两次遍历。

![](img/ea7716ce68438c0a4e0a9f5fa8354f08_772_0.png)

注意：某些统计过程会多次遍历数据。

## 在不稳定数据上创建数据视图

避免在结构经常更改的文件上创建视图。如果视图描述了原始数据文件的结构，则每次文件更改时都需要对视图进行更改。

例如，假设您创建了一个将数据文件 Company.Roster 与数据文件 Company.Demog 合并的视图。Roster 包含变量 LastName 和 FirstName，Company.Demog 包含变量 LastName、Address 和 Age，如下所示。

**Company.Roster**

| 变量 | 类型 | 长度 |
|----------|------|--------|
| LastName | Character | 20 |
| FirstName | Character | 15 |

**Company.Demog**

| 变量 | 类型 | 长度 |
|----------|------|--------|
| LastName | Character | 20 |
| Address | Character | 45 |
| Age | Numeric | 3 |

假设 Company.Roster 和 Company.Demog 均按 LastName 排序。您可以使用 MERGE 语句将这两个数据文件合并为名为 Company.Roster_View 的视图，如下所示。

```
data company.roster_view/view=company.roster_view;
merge company.roster company.demog;
by lastname;
run;
```

现在假设 Company.Roster 发生更改，LastName 改名为 Surname。您的数据视图也必须相应更新。

**Company.Roster**

| 变量 | 类型 | 长度 |
|----------|------|--------|
| Surname | Character | 20 |
| FirstName | Character | 15 |

**Company.Demog**

| 变量 | 类型 | 长度 |
|----------|------|--------|
| LastName | Character | 20 |
| Address | Character | 45 |
| Age | Numeric | 3 |

```
data roster_view/view=roster_view;
merge company.roster company.demog(rename=(LastName=Surname));
by lastname;
run;
```

如果 Company.Roster 再次更改，使得 Surname 和 FirstName 合并为一个名为 FullName 的变量，那么您的数据视图代码需要进行额外更改。虽然这是一个简单的示例，但您可以看到，基于不稳定数据的数据视图将需要额外的维护工作。

## 对比示例：创建和读取 SAS 数据视图

### 概述

假设您有两个从同一原始数据文件创建的 SAS 数据集，Retail.Custview 和 Retail.Custdata。Retail.Custview 是一个 DATA 步骤视图，Retail.Custdata 是一个数据文件。您可以使用这两个数据集来比较每个所需的磁盘空间以及读取每个所使用的资源：

- 数据视图
- 数据文件

以下示例程序展示了每种技术。您可以将这些示例用作在您自己的环境中创建基准程序的模型。您的结果可能会因数据结构、操作环境和站点可用资源而异。您还可以查看有关使用 SAS DATA 步骤视图的一般建议。

### 编程技术

### 数据视图

此程序从原始数据文件读取数据，创建名为 Retail.Custview 的 SAS DATA 步骤视图，然后从新的 DATA 步骤视图读取数据。第一个 DATA 步骤创建数据视图 Retail.Custview。第二个 DATA 步骤从 DATA 步骤视图读取数据。

```
data retail.custview / view = retail.custview;
   infile flat;
   input @1   Customer_ID      12.
       @13  Country           $2.
       @15  Gender            $1.
       @16  Personal_ID       $15.
       @31  Customer_Name     $40.
       @71  Customer_FirstName $20.
       @91  Customer_LastName  $30.
      @121  Birth_Date        date9.
      @130  Customer_Address   $45.
      @175  Street_ID          12.
      @199  Street_Number      $8.
      @207  Customer_Type_ID   8.;
   run;
data null;
   set retail.custview;
   run;
```

### 数据文件

此程序从原始数据文件读取数据，创建名为 Retail.Custdata 的 SAS 数据文件，并从新的 SAS 数据文件读取数据。第一个 DATA 步骤创建数据文件 Retail.Custdata。第二个 DATA 步骤从数据文件读取数据。

```
data retail.custdata;
   infile file1;
   input @1
         Customer_ID 12.
         @13 Country $2.
         @15 Gender $1.
         @16 Personal_ID $15.
         @31 Customer_Name $40.
         @71 Customer_FirstName $20.
         @91 Customer_LastName $30.
         @121 Birth_Date date9.
         @130 Customer_Address $45.
         @175 Street_ID 12.
         @199 Street_Number $8.
         @207 Customer_Type_ID 8.;
run;
data null;
   set retail.custdata;
run;
```

### 一般建议

- 创建 SAS DATA 步骤视图以避免存储原始数据文件及其在 SAS 数据文件中的副本。
- 如果平面文件的内容（但不是结构）是动态的，请使用 SAS DATA 步骤视图。
- 创建 DATA 步骤视图以使用合并或连接来组合多个 SAS 数据集。
- 创建 DATA 步骤视图以对常用子集进行数据子集化。

### 摘要

## 减少字符变量的数据存储空间

SAS 按每字节一个字符存储字符数据。字符变量的默认长度为 8 字节。您可以使用 LENGTH 语句来增加或减少字符变量的长度。您还可以使用其他编码技术来减少存储字符数据所需的空间。

## 减少数值变量的数据存储空间

SAS 以浮点表示形式存储数值数据。数值变量的默认长度为 8 字节。您可以使用 LENGTH 语句来减少数值变量的长度。读取缩短长度的数值变量需要较少的 I/O 但更多的

