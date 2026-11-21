

## 案例问题 1

Data Files needed for this Case Problem: Coronado.xlsx, Creamery Tables.accdb

**Coronado Creamery** George Brown 是 Coronado Creamery（位于加利福尼亚州圣地亚哥外的 Coronado Beach 附近的一家冰淇淋店）的所有者。他正在考虑扩大其成功的业务，但希望分析该店过去四年运营的销售数据。他想探索在此期间客户对不同甜点产品的偏好如何变化，以及哪些因素影响客流量的大小。完成以下任务：

- 1. 打开位于数据文件中 Excel11 > Case1 文件夹内的 **Coronado** 工作簿，然后将工作簿另存为 **Coronado Creamery**，保存位置由您的教师指定。
- 2. 在 Documentation 工作表中，输入您的姓名和日期。
- 3. 在 Monthly Sales 工作表中，构建一个查询，从位于 Excel11 > Case1 文件夹内的 **Creamery Tables** Access 数据库文件的 Daily Orders 表中检索数据，然后执行以下操作：
  - a. 删除除 Date 和 Orders 列以外的所有列。
  - b. 将 Date 列的格式从 Date/Time 更改为 Date。
  - c. 添加一个包含 Date 列中日期的每个月最后一天的列，然后将该列重命名为 **Month**。
  - d. 按 Month 列对数据进行分组，添加一个名为 **Average Monthly Orders** 的新列，显示 Orders 列中值的平均值。
  - e. 将查询名称更改为 **Average Monthly Orders**，然后将查询数据加载到 Monthly Sales 工作表中从单元格 A4 开始的 Excel 表中。
  - f. 将范围 B5:B52 中的平均月订单值格式化为一位小数。
- 4. 使用范围 A4:B52 中的数据创建一个预测工作表，预测截至 12/31/2018 的平均日销售额，假设存在 12 个月的季节性模式和 90% 的预测置信区间。将工作表命名为 **Forecasted Sales**，然后将预测图表的大小调整为覆盖范围 C2:E21。将 Forecasted Sales 工作表移动到 Monthly Sales 工作表之后。
- 5. 构建指向位于 **Creamery Tables** Access 数据库文件中的 Daily Orders、Products List 和 Product Orders 表的查询，仅创建到数据源的连接并将数据添加到数据模型中。
- 6. 转到 Power Pivot 中的数据模型，通过 Date 字段将 Daily Orders 表链接到 Product Orders 表。通过 ProductType 字段将 Product Orders 表链接到 Product List 表。
- 7. 在 Daily Orders 工作表的单元格 A4 中插入以下数据透视表，使用数据模型按日期和产品类型显示平均客户订单：
  - a. 将 Product Orders 表中的 Customer Orders 字段放置在表的值区域中。更改值字段设置，以便使用无小数位的数字格式显示该字段的平均值。
  - b. 将 Daily Orders 中的 Date 字段放置在行区域中。Excel 生成 Date (Year)、Date (Quarter) 和 Date (Month) 字段，对数据透视表进行大纲显示。
  - c. 将 Product List 表中的 Product Name 列放置在列区域中。
  - d. 使用 PivotTable Tools 设计选项卡上的布局组中的合计按钮，关闭行和列的总计。
  - e. 展开每个年份的日期大纲，以显示季度销售平均值。
- 8. George 想要研究每天下单的平均订单数量在一年中的不同时间和一周中的不同天数如何变化。插入一个标题为 **Product Report** 的 Power View 工作表，然后创建以下数据可视化，以探索平均销售额在一年中的不同时间和一周中的不同天数如何变化：
  - a. 在工作表的左上角四分之一区域，创建一个折线图，绘制 Daily Orders 表中 Orders 字段的平均值与 Date (Month) 字段。使用 Date (Year) 字段添加图例，以便为每个年份绘制单独的线条。（提示：通过在值区域的度量值列表中选择 Average 来显示平均客户订单。）
  - b. 通过创建一个堆叠条形图来比较工作日和周末的销售额，该图表的平均 Orders 字段与 Daily Orders 表中的 Weekend 字段作为图表轴。在图表上显示数据标签。将图表放置在工作表的右上角四分之一区域。
  - c. George 想要研究平均订单量如何随产品和年份变化。在工作表的下半部分，创建一个柱状图，图表轴上包含 Product Orders 表中 Customer Orders 字段的平均值和 Product List 表中的 Product Name 字段。在图表上显示数据标签。通过将 Daily Orders 表中的 Date (Year) 字段添加到垂直多重区域，显示此图表的多个副本。
  - d. 打印您的 Power View 工作表的一份副本，缩放到单页。
- 9. George 想要探索天气是否在销售中起作用。插入一个名为且标题为 **Weather Effects** 的 Power View 工作表，然后创建以下可视化：
  - a. 在工作表的左下角，构建一个条形图，显示 Daily Orders 表中 Weather 字段对应的 Orders 字段平均值。在图表上显示数据标签。
  - b. 在工作表的右半部分，构建一个散点图，使用 Daily Orders 表中的 MaxTemp 字段作为 x 值，Orders 字段作为 y 值，Date 字段在详细信息区域中，Weather 字段在颜色区域中。（由于数据集的大小，Power View 在散点图中仅显示代表性样本。）
  - c. 打印 Power View 工作表的一份副本，缩放到单页。
- 10. 打印 Power View 工作表的一份副本，缩放到单页。保存工作簿，然后关闭它。

## 案例问题 2

Data Files needed for this Case Problem: Food.xlsx, Foodborne Illness.accdb

### 食品安全监测者

Leah Simpson 是 Food Safety Monitors（一个非营利倡导团体，旨在帮助防止受污染食品和准备不当导致的食源性疾病传播）的研究人员。她请求您的帮助，开发一个 Excel 工作簿来跟踪过去十七年的食物中毒事件。Leah 想要探索食源性疾病类型、消费的食物和用餐地点之间的关系。她还想要比较 17 年期间各州之间的食源性疾病发生率。完成以下任务：

- 1. 打开位于数据文件中 Excel11 > Case2 文件夹内的 **Food** 工作簿，然后将工作簿另存为 **Food Safety Monitors**，保存位置由您的教师指定。
- 2. 在 Documentation 工作表中，输入您的姓名和日期。
- 3. 在 Annual Incidents 工作表中，创建以下查询以提取食源性疾病的年度事件：
  - a. 连接到位于 Excel11 > Case2 文件夹内的 **Foodborne Illness** Access 数据库文件，然后选择 Illness 表。
  - b. 删除查询中除 Date 和 Illnesses 列以外的所有列。
  - c. 添加一个名为 **Year** 的列，包含每条记录的年份值。（提示：在添加列选项卡中，单击日期按钮，然后选择年份作为要创建的值。）
  - d. 按 Year 列对数据进行分组，创建一个名为 Foodborne Illnesses 的新列，包含 Illnesses 字段的总和。
  - e. 将查询名称更改为 Annual Illnesses。
  - f. 将查询数据加载到 Annual Incidents 工作表中从单元格 A4 开始的 Excel 表中。
  - g. 在范围 B5:B21 中，格式化值以添加千位分隔符且不显示小数位。
- 4. 在范围 C4:J21 中创建 Foodborne Illnesses 与 Year 的散点图，并向图表添加指数曲线趋势线。格式化图表以使其易于阅读和解释。
- 5. 创建指向 Foodborne Illness Access 数据库中以下表内容的查询：Food Lookup、Genus Species Lookup、Genus Subspecies Lookup、Illness 和 Meal Location Lookup。使每个查询创建到数据的连接并将数据加载到数据模型中，但在工作簿中不创建 Excel 表。（提示：要快速加载所有五个数据库表，请在导航器对话框中单击选择多个项目复选框，然后选择每个表以加载到数据模型中。）
- 6. 在 Power Pivot 中，使用公共字段将 Illness 表链接到 Genus Species Lookup、Genus Subspecies Lookup、Meal Location Lookup 和 Food Lookup 表。
- 7. Leah 想要了解不同类型食源性疾病年度事件的详细信息。在 Incidents by Year 工作表的单元格 A4 中插入一个数据透视表，显示 Illness 表中 Illnesses 字段的总和，按 Genus Species Lookup 表中的 Genus Species 字段（在列区域中）和 Illness 表中的 Date 字段（在行区域中）进行细分。使用千位分隔符且不显示小数位来格式化 Illnesses 的总和值。
- 8. Leah 还想知道这些疾病的食物来源。在 Incidents by Food Group 工作表中，从单元格 A4 开始创建一个数据透视表，显示 Illnesses 字段的总和，按列区域中的 Genus Species 字段和行区域中的 Food Group 字段进行细分。使用千位分隔符且不显示小数位来格式化 Illnesses 的总和值。
- 9. Leah 想要按用餐地点细分疾病情况。在 Incidents by Location 工作表中，创建一个数据透视表，显示 Illnesses 字段的总和，按 Genus Species 字段（列区域）和 Meal Location 字段（行区域）进行细分。使用千位分隔符且不显示小数位来格式化 Illnesses 的总和值。
- 10. 插入一个工作表名称和标题均为 Foodborne Illnesses 的 Power View 工作表，然后添加以下数据可视化：
  - a. 在工作表的上半部分，创建一个柱状图，图表轴上包含 Illnesses 字段以及 Genus Species 和 Genus Subspecies 字段。在图表上显示数据标签。
  - b. 在左下角，创建一个柱状图，将 Illnesses 字段与 Food Group 字段进行对比绘制。在图表上显示数据标签。
  - c. 在右下角，创建一个柱状图，将 Illnesses 字段与 Meal Location 字段进行对比绘制。在图表上显示数据标签。
- 11. 验证您可以按任何属种、食物组或用餐地点筛选 Power View 工作表。此外，验证您可以钻取属种的柱状图以查看按属亚种划分的疾病情况。
- 12. Leah 想要知道哪些州的食源性疾病年均发生率最高。创建一个 Power Map，选择区域可视化（布局窗格中第一行的最后一个可视化选项）。将 State 字段放置在位置框中，将 Illnesses 字段放置在值框中。将 Illnesses 字段的汇总度量从总和更改为平均值。食源性疾病平均值较高的州在地图上将显示为深色。
- 13. 保存工作簿，然后关闭它。

