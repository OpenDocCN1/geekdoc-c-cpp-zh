

## 编程示例：销售数据分析

一家公司有六名销售人员。每个月，他们出差销售公司的产品。每月末，每位销售人员的总销售额，连同该销售人员的 ID 和月份，都会记录在一个文件中。每年末，公司经理希望以以下表格形式查看此报告：

--- 年度销售报告 ---

| ID | QT1 | QT2 | QT3 | QT4 | 总计 |
|---|---|---|---|---|---|
| 12345 | 1892.00 | 0.00 | 494.00 | 322.00 | 2708.00 |
| 32214 | 343.00 | 892.00 | 9023.00 | 0.00 | 10258.00 |
| 23422 | 1395.00 | 1901.00 | 0.00 | 0.00 | 3296.00 |
| 57373 | 893.00 | 892.00 | 8834.00 | 0.00 | 10619.00 |
| 35864 | 2882.00 | 1221.00 | 0.00 | 1223.00 | 5326.00 |
| 54654 | 893.00 | 0.00 | 392.00 | 3420.00 | 4705.00 |
| 总计 | 8298.00 | 4906.00 | 18743.00 | 4965.00 |

按销售人员计算的最大销售额：ID = 57373，金额 = $10619.00

按季度计算的最大销售额：季度 = 3，金额 = $18743.00

在此报告中，QT1 代表第 1 季度（1 月至 3 月），QT2 代表第 2 季度（4 月至 6 月），QT3 代表第 3 季度（7 月至 9 月），QT4 代表第 4 季度（10 月至 12 月）。

销售人员的 ID 存储在一个文件中；销售数据存储在另一个文件中。销售数据的形式如下：

```
salesPersonID month saleAmount
.
.
.
```

此外，销售数据没有特定顺序；它不是按 ID 排序的。

销售数据示例如下：

```
12345 1 893
32214 1 343
23422 3 903
57373 2 893
.
.
.
```

让我们编写一个程序，生成指定格式的输出。

- **输入** 一个包含每个销售人员 ID 的文件和一个包含销售数据的第二个文件。
- **输出** 一个包含上述格式年度销售报告的文件。

### 问题分析与算法设计

根据问题的要求，很明显，每个销售人员的主要组成部分是销售人员的 ID、季度销售额和年度总销售额。由于这些组件的类型不同，我们可以借助结构体将它们分组，定义如下：

```
struct salesPersonRec
{
    string ID;                   //salesperson's ID
    double saleByQuarter[4];     //array to store the total
                                 //sales for each quarter
    double totalSale;            //salesperson's yearly sales amount
};
```

由于有六名销售人员，我们使用一个包含六个元素的数组，每个元素的类型为 salesPersonRec，定义如下：

```
salesPersonRec salesPersonList[NO_OF_SALES_PERSON];
```

其中 NO_OF_SALES_PERSON 的值为 6。

由于程序要求我们查找公司每个季度的总销售额，我们需要一个包含四个元素的数组来存储数据。请注意，此数据将用于确定销售额最高的季度。因此，程序还需要以下数组：

```
double totalSaleByQuarter[4];
```

请回顾，在 C++ 中，数组索引从 0 开始。因此，totalSaleByQuarter[0] 存储第 1 季度的数据，totalSaleByQuarter[1] 存储第 2 季度的数据，以此类推。

在整个讨论中，我们将引用这些变量。

数组 salesPersonList 如图 9-9 所示。

### 图 9-9 数组 salesPersonList

![](img/aa84ba351d82a9d82a66bc1df372151c_679_0.png)

程序的第一步是将销售人员的 ID 读入数组 salesPersonList，并将每个销售人员的季度销售额和总销售额初始化为 0。此步骤后，数组 salesPersonList 如图 9-10 所示。

### 图 9-10 初始化后的数组 salesPersonList

![](img/aa84ba351d82a9d82a66bc1df372151c_679_1.png)

下一步是处理销售数据。处理销售数据非常直接。对于销售数据文件中的每个条目：

- 1. 读取销售人员的 ID、月份和当月销售额。
- 2. 搜索数组 `salesPersonList` 以定位对应此销售人员的元素。
- 3. 确定月份对应的季度。
- 4. 通过添加当月销售额来更新该季度的销售额。

处理完销售数据文件后：

- 1. 计算按销售人员汇总的总销售额。
- 2. 计算按季度汇总的总销售额。
- 3. 打印报告。

此讨论转化为以下算法：

- 1. 初始化数组 `salesPersonList`。
- 2. 处理销售数据。
- 3. 计算按季度汇总的总销售额。
- 4. 计算按销售人员汇总的总销售额。
- 5. 打印报告。
- 6. 计算并打印按销售人员汇总的最大销售额。
- 7. 计算并打印按季度汇总的最大销售额。

为了降低主程序的复杂性，让我们为这七个步骤中的每一个编写一个单独的函数。

### 函数 initialize

此函数从输入文件读取销售人员的 ID，并将销售人员的 ID 存储在数组 `salesPersonList` 中。它还将每个销售人员的季度销售额和总销售额初始化为 0。此函数的定义如下：

```
void initialize(ifstream& inData,
                salesPersonRec list[],
                int listSize)
{
    int index;
    int quarter;

    for (index = 0; index < listSize; index++)
    {
        inData >> list[index].ID; //get salesperson's ID

        for (quarter = 0; quarter < 4; quarter++)
            list[index].saleByQuarter[quarter] = 0.0;

        list[index].totalSale = 0.0;
    } //end initialize
```

### 函数 getData

此函数从输入文件读取销售数据，并将相应信息存储在数组 salesPersonList 中。此函数的算法如下：

- 1. 读取销售人员的 ID、月份和当月销售额。
- 2. 搜索数组 salesPersonList 以定位对应此销售人员的元素。（由于销售人员的 ID 未排序，我们将使用顺序搜索来搜索数组。）
- 3. 确定月份对应的季度。
- 4. 通过添加当月销售额来更新该季度的销售额。

假设读取的条目是：

```
57373 2 350
```

在此处，销售人员的 ID 为 57373，月份为 2，销售额为 350。假设数组 salesPersonList 如图 9-11 所示。

| | ID | saleByQuarter | | | totalSale |
|---|---|---|---|---|---|
| salesPersonList[0] | 12345 | 150.80 | 0.0 | 0.0 | 654.92 | 0.0 |
| salesPersonList[1] | 32214 | 0.0 | 439.90 | 0.0 | 0.0 | 0.0 |
| salesPersonList[2] | 23422 | 0.0 | 0.0 | 0.0 | 564.76 | 0.0 |
| salesPersonList[3] | 57373 | 354.80 | 0.0 | 0.0 | 0.0 | 0.0 |
| salesPersonList[4] | 35864 | 0.0 | 0.0 | 763.90 | 0.0 | 0.0 |
| salesPersonList[5] | 54654 | 783.45 | 0.0 | 0.0 | 563.80 | 0.0 |

### 图 9-11 数组 salesPersonList

现在，ID 57373 对应数组元素 salesPersonList[3]，月份 2 对应第 1 季度。因此，将 350 加到 354.80 上，得到新金额 704.80。处理此条目后，数组 salesPersonList 如图 9-12 所示。

### 图 9-12 处理条目 57373 2 350 后的数组 salesPersonList

![](img/aa84ba351d82a9d82a66bc1df372151c_682_0.png)

函数 getData 的定义如下：

```
void getData(ifstream& infile, salesPersonRec list[],
                     int listSize)
{
    int index;
    int quarter;
    string sID;
    int month;
    double amount;

    infile >> sID;             //get salesperson's ID

    while (infile)
    {
        infile >> month >> amount; //get the sale month and
                                   //the sale amount

        for (index = 0; index < listSize; index++)
            if (sID == list[index].ID)
                break;
        if (1 <= month && month <= 3)
            quarter = 0;
        else if (4 <= month && month <= 6)
            quarter = 1;
        else if (7 <= month && month <= 9)
            quarter = 2;
        else
            quarter = 3;

        if (index < listSize)
            list[index].saleByQuarter[quarter] += amount;
        else
            cout << "Invalid salesperson's ID." << endl;

        infile >> sID;
    } //end while
} //end getData
```

### 函数 saleByQuarter

此函数查找公司每个季度的总销售额。要查找每个季度的总销售额，我们将每个销售人员在该季度的销售额相加。显然，此函数必须能够访问数组 salesPersonList 和数组 totalSaleByQuarter。此函数还需要知道每个数组的行数。因此，此函数有三个参数。此函数的定义如下：

```
void saleByQuarter(salesPersonRec list[], int listSize,
double totalByQuarter[])
{
    int quarter;
    int index;

    for (quarter = 0; quarter < 4; quarter++)
        totalByQuarter[quarter] = 0.0;

    for (quarter = 0; quarter < 4; quarter++)
        for (index = 0; index < listSize; index++)
            totalByQuarter[quarter] +=
                list[index].saleByQuarter[quarter];
} //end saleByQuarter
```

### 函数 totalSalesByPerson

此函数查找每个销售人员的年度销售额。要查找员工的年度销售额，我们将该员工四个季度的销售额相加。显然，此函数必须能够访问数组 salesPersonList。此函数还需要知道数组的大小。因此，此函数有两个参数。
此函数的定义如下：

```
void totalSalesByPerson(salesPersonRec list[], int listSize)
{
    int index;
    int quarter;
```

