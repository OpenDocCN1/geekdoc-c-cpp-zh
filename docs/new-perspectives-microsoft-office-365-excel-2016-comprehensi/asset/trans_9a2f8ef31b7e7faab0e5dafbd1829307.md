

## 案例问题 3

本案例问题所需的数据文件：Fortcis.xlsx, Fortcis Sales.csv, Fortcis Stores.csv, Fortcis Products.csv

**Fortcis Sport** Ray Stohler 是 Fortcis Sport 的一名销售分析师，Fortcis Sport 是一家位于美国西部的连锁体育用品商店。Ray 正在编写一份销售报告，将详细列出客户购买 Fortcis Sport 自行车产品线的情况。他拥有包含两年销售数据的 CSV 文件。Ray 希望你在这段时间内比较网站销售与实体店销售。他还希望你探索，对女士骑行服装日益增长的兴趣是否体现在公司的服装销售中。完成以下任务：

- 1. 打开位于 Data Files 中 Excel11 > Case3 文件夹内的 **Fortcis** 工作簿，然后将工作簿另存为 **Fortcis Sport**，保存位置由您的指定教师确定。
- 2. 在 Documentation 工作表中，输入您的姓名和日期。
- 3. 在 Sales Trend 工作表中，使用查询编辑器连接到位于 Excel11 > Case3 文件夹中的 **Fortcis Sales** CSV 文件，然后执行以下操作：
  - a. 删除除 Sales Date 和 Revenue 列之外的所有列。
  - b. 创建名为 **Month** 的列，用于存储每笔交易的月末日期。
  - c. 按 **Month** 列对数据进行分组，创建名为 **Monthly Revenue** 的新列，显示数据中每个 24 个月的收入值总和。
  - d. 将查询名称更改为 **Monthly Revenue**，然后将查询加载到 Sales Trend 工作表单元格 A4 处的 Excel 表中。
  - e. 将范围 B5:B28 中的月度收入值格式化为货币，不显示小数位。
- 4. 在 Sales Trend 工作表中，插入带直线的散点图，数据范围为 A4:B28，并调整大小以覆盖范围 C4:L22。设置图表格式，使其易于阅读和解读。
- 5. 向图表中添加线性趋势线，以突出显示过去两年每月销售的总体趋势，即使存在季节性销售波动。
- 6. 基于范围 A4:B28 中的数据，创建名为 **Revenue Forecast** 的预测工作表，预测截至 12/31/2020 的每月销售额，假设季节周期为 12 个月，并为预测值包含 95% 的置信区间。将预测图表调整为覆盖范围 C2:E23。请注意，预测值周围越来越宽的置信带表明预测在更远的未来精度较低。将工作表移动到 Sales Trend 工作表之后。
- 7. 创建以下查询，仅创建连接并将数据加载到数据模型中：
  - a. 访问 **Fortcis Sales** CSV 文件。删除查询编辑器生成的“更改类型”步骤，然后插入一个新步骤，将 Sales Date 列的数据类型设置为 Date，Units Sold 列设置为 Whole Number，Revenue 列设置为 Decimal Number。检索文件中的所有列。
  - b. 从 **Fortcis Stores** CSV 文件中检索除 Street、Phone 和 Manager 之外的所有列。
  - c. 从 **Fortcis Products** CSV 文件中检索除 Unit Price 列之外的所有列。
- 8. 定义以下表关系：通过 StoreID 字段连接 Fortcis Sales 和 Fortcis Stores 表。通过 ProductID 字段连接 Fortcis Sales 和 Fortcis Products 表。

- 9. 在 Product Revenue 工作表中，从单元格 A4 开始插入一个透视表，显示 Fortcis Sales 表中 Revenue 字段的总和，按 ROWS 区域中的 Sales Date 字段和 COLUMNS 区域中的 Group 字段进行分解。将收入值格式化为货币，不显示小数位。

- 10. 在 Power Pivot 中打开数据模型，然后按指定顺序创建以下层次结构：
  - a. 在 Fortcis Sales 表中，创建 **Date** 层次结构，包含 Sales Date (Year)、Sales Date (Quarter)、Sales Date (Month) 和 Sales Date 字段。
  - b. 在 Fortcis Stores 表中，创建 **Location** 层次结构，包含 StoreType、Region、State 和 City State 字段。
  - c. 在 Fortcis Products 表中，创建 **Product** 层次结构，包含 Group、Subgroup 和 Product Description 字段。

- 11. 在 Products and Locations 工作表的单元格 A4 中插入一个透视表，按 Product 层次结构（COLUMNS 区域）和 Location 层次结构（ROWS 区域）分解总收入。向下钻取表格，以便显示三家科罗拉多州商店的男式和女式夹克销售额。将 Revenue 字段的总和格式化为货币，不显示小数位。

- 12. 插入名为 **Sales Report** 且标题为 **Sales Report** 的 Power View 工作表，然后添加以下可视化效果：
  - a. 在工作表左半部分，显示一个包含 Fortcis Stores 和 Fortcis Sales 表中 StoreType、Region、City State 和 Revenue 字段的表格。将收入值格式化为货币，不显示小数位。（_提示：_ 选择 Revenue 列中的任意收入值，然后应用 DESIGN 选项卡 Number 组中的货币格式。）
  - b. 在工作表右上角四分之一区域，插入一个条形图，显示 Revenue 字段的值，并将 Fortcis Stores 表中 Location 层次结构的所有字段放在图表的 AXIS 区域中，以便用户可以从 StoreType 向下钻取到 City State。在图表上显示数据标签。
  - c. 在工作表右下角四分之一区域，插入一个柱形图，显示销售收入，并将 Product 层次结构的所有字段放在 AXIS 区域中。在图表上显示数据标签。
  - d. 向下钻取条形图，以显示按四个销售区域（中西部、山区、太平洋地区和西南地区）分解的实体店收入值。使用柱形图筛选表格和条形图，仅显示服装销售的收入。
  - e. 将 Power View 工作表按当前形式缩放到单页打印。

- 13. Ray 想要探索公司网站对销售的影响。插入一个 Power View 工作表，将工作表重命名为 **Website Sales**，添加标题 **Website Sales**，然后执行以下操作：
  - a. 在工作表左上角四分之一区域，创建一个收入折线图，将 Sales Date (Year) 字段放在图表轴上，将 StoreType 字段作为图表图例。将图例放在折线图下方。
  - b. 在工作表右上角四分之一区域，创建一个收入饼图，扇区颜色由 Fortcis Products 表中的 Product 层次结构定义。将图例放在图表下方。
  - c. 在工作表下半部分，创建多个销售收入柱形图版本，将 StoreType 字段作为图表轴，并使用 Sales Date (Year) 字段定义垂直分面。在图表上显示数据标签。
  - d. 在饼图中，单击 Clothing 扇区，以便工作表仅比较 Fortcis Sport 自行车服装系列的网站和实体店销售额。
  - e. 将 Power View 工作表按当前形式缩放到单页打印。

- 探索 14. 插入名为 **Clothing Sales** 且标题为 **Clothing Sales** 的 Power View 工作表。此工作表将按性别探索服装销售。将 Fortcis Products 表中的 Gender 字段拖入 Filters 区域。从 Gender 类别列表中，仅选择 Men 和 Women 复选框，以仅显示专为男性和女性设计的商品数据。向 Clothing Sales 工作表添加以下可视化效果：
  - a. 在工作表上半部分，插入一个显示销售收入的柱形图。将 Subgroup 和 Product Description 字段添加到图表轴，并向图表柱添加数据标签。
  - b. 在右下角四分之一区域，插入一个折线图，将收入与 Sales Date (Year) 字段进行对比，并将 Gender 字段作为图表图例，以显示过去两年男式和女式服装销售的不同折线。
  - c. 在左下角四分之一区域，插入一个收入饼图，饼图扇区颜色由 Gender 字段设置。通过将 Sales Date (Year) 字段添加到 Vertical Multiples 区域，为每个年份创建单独的饼图。
  - d. 在柱形图中，单击 **Shoes** 子组以筛选其他图表，仅显示鞋类销售。
  - e. 将 Power View 工作表按当前形式缩放到单页打印。

- 探索 15. 创建以下销售数据的 Power Map，以确定大多数 Fortcis 客户的位置：
  - 在地图中使用 CustState 字段（包含每个客户的居住州）作为标记位置。
  - 将地图可视化更改为 Region，以便 Power Map 根据州边界填充标记。
  - 使用销售收入总和作为标记值，以便客户基数较大的州以较深颜色突出显示。
  - 单击 HOME 选项卡 Insert 组中的 2D Chart 按钮，添加一个柱形图，显示 Fortcis Sport 客户数量最多的州。

- 16. 关闭 Power Map 窗口，然后保存并关闭 Excel 工作簿。

## 案例问题 4

本案例问题所需的数据文件：Aviary.xlsx, Bird Data.csv, Migration Data.csv

## Aviary Unlimited

Dixie Eberle 是 Aviary Unlimited 的一名研究员，该公司是一家致力于保护濒危鸟类物种的非营利组织。她研究的一部分是追踪迁徙路线。她汇编了八只使用 GPS 监视器追踪了一年的火鸡秃鹫（*Cathartes aura*）的迁徙数据。她希望您将这些数据导入 Excel 并分析迁徙数据，了解鸟类在一年内遵循的路线以及每只鸟在旅程中飞行的距离。完成以下任务：

- 1. 打开位于 Data Files 中 Excel11 > Case4 文件夹内的 **Aviary** 工作簿，然后将工作簿另存为 **Aviary Unlimited**，保存位置由您的指定教师确定。
- 2. 在 Documentation 工作表中，输入您的姓名和日期。
- 3. 创建一个查询，检索位于 Excel11 > Case4 文件夹中的 **Bird Data** CSV 文件中关于八只鸟的数据。删除 Species、Tracking 和 Tracker 列。仅创建到数据的连接并将其加载到数据模型中。

- 探索 4. 创建一个查询，检索位于 Excel11 > Case 4 文件夹中的 Migration Data CSV 文件中从 9/1/2016 到 8/31/2017 的每只鸟移动的详细信息。在查询中，创建名为 **Date** 的新列，仅包含 DateTime 列中的日期值。（*提示：* 选择 DateTime 列，单击 Add Column 选项卡 From Date & Time 组中的 Date 按钮，然后单击 Date Only。）将 Date 列拖到 Tag 和 DateTime 列之间以重新排列列。仅创建到数据源的连接并将其加载到数据模型中。

