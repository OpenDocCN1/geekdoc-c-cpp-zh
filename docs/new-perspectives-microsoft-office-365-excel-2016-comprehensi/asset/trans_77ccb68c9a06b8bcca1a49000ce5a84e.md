

## 案例问题 4

本案例问题所需的数据文件：Sales.xlsx

**BePresent** BePresent 是位于亚利桑那州尤马市的一家社交网络咨询公司，负责策划、实施和跟踪社交网络活动，帮助小企业主在互联网上建立强大的影响力。销售经理 Alana Laidlaw 定期制作关于社交网络活动响应率的报告。她请求你帮助她分析去年入门活动表现的数据。请完成以下任务：

- 1. 打开位于数据文件中 Excel5 > Case4 文件夹内的 Sales 工作簿，然后将工作簿另存为 Intro Sales，保存位置由你的指定教师确定。

- 2. 在 Documentation 工作表中，输入你的姓名和日期。

- 3. 在 Campaigns 工作表中，创建一个 Excel 表格。将表格重命名为 CampaignsTbl。将 Responses 列设置为数字格式，不带小数位，并使用逗号分隔符。应用你选择的表格样式。

- 4. 复制 Campaigns 工作表，然后将副本重命名为 Sorted Campaigns。（提示：按住 Ctrl 键，将 Campaigns 工作表选项卡拖动到 Campaigns 工作表选项卡的右侧，以复制工作表。）按社交媒体类型升序排序表格，然后按月份（一月、二月、三月……）按时间顺序排序，最后按名称升序排序。

- 5. 复制 Campaigns 工作表，然后将副本重命名为 Filter with Total Row。为 Type 字段插入一个分切器。将分切器移动到第 1 行。使分切器样式与你为 CampaignsTbl 表格选择的样式匹配。调整分切器的高度和宽度，以消除多余空间。

- 6. 显示一月至六月期间发生的 Facebook 活动记录。按 Responses 降序排序筛选后的数据。

- 7. 向表格中添加一个总计行，用于计算筛选数据的 Responses 平均值。将总计行中的标签更改为 Average。

- 8. 复制 Campaigns 工作表，然后将副本重命名为 Campaign Subtotals。包括计算每月总 Responses 和每种社交媒体类型总 Responses 的小计。（提示：请记住先对数据进行排序，然后添加两组小计。第二次使用小计命令时，不要替换现有的小计。）

- 9. 复制 Campaigns 工作表，然后将副本重命名为 Bottom 15 Campaigns。使用“前 N 名”筛选器显示 Responses 最低的 15 个活动（每行代表一个活动）。对筛选后的表格进行排序，使 Responses 最低的排在最前面。

- 10. 基于 Campaigns 工作表中的 CampaignsTbl 表格，在新工作表中创建图 5-49 所示的数据透视表和数据透视图，以汇总社交媒体响应。将工作表重命名为 PivotTableChart by Month。

## 图 5-49 社交媒体响应的数据透视表和数据透视图

| | 响应数 | 描述 | 类型 | 月份 |
|---|---|---|---|---|
| 一月 | 28058 | 140455 | 154667 | 323210 |
| 二月 | 153711 | 143262 | 73490 | 370463 |
| 三月 | 63806 | 97757 | 14382 | 175945 |
| 四月 | 89217 | 31561 | 82144 | 202922 |
| 五月 | 8016 | 36436 | 44665 | 189117 |
| 六月 | 136210 | 144810 | 116675 | 397695 |
| 七月 | 69968 | 69159 | 166167 | 303554 |
| 八月 | 175230 | 145378 | 169891 | 490499 |
| 九月 | 131135 | 8628 | 205804 | 345567 |
| 十月 | 21237 | 29038 | 232545 | 178220 |
| 十一月 | 24444 | 55832 | 9402 | 39278 |
| 十二月 | 2906 | 3374 | 10239 | 64618 |
| 总计 | 954260 | 787372 | 1260934 | 3002566 |

- 11. 基于 Campaigns 工作表中的 CampaignsTbl 表格，在新工作表中创建图 5-50 所示的数据透视表，使用月份作为筛选器，按描述和类型对 Responses 求和。为 Type 和 月份 插入分切器。设置分切器格式以与数据透视表协调，根据需要调整分切器大小，然后将其放置在数据透视表旁边。将工作表重命名为 PivotTable Response Analysis。

## 图 5-50 显示分析社交媒体响应销售的数据透视表

| 月份 | (全部) | | | | |
|---|---|---|---|---|---|
| Responses 求和 | 行标签 | 列标签 | | | |
| #CheckMeOut | | | 787,372 | 1,260,934 | |
| #Introduction | 202,025 | | | | |
| Event | 375,226 | | | | |
| Shared | 376,399 | | | | |
| Likes | 376,399 | | | | |
| 总计 | 954,260 | 787,372 | 1,260,934 | 3,002,566 | |

- 12. 基于 Campaigns 工作表中的 CampaignsTbl 表格，在新工作表中创建图 5-51 所示的数据透视表和分切器，按名称显示总 Responses，并以月份作为筛选器。包括第二个计算，显示按名称划分的每个 Responses 占总 Responses 的百分比。（提示：在“值字段设置”对话框中，使用“显示方式”选项卡将值显示为列总计的百分比。）使用匹配的样式设置数据透视表和分切器的格式，并根据需要调整分切器的高度和宽度以改善其外观。将工作表重命名为 PivotTable Response by Name。

## 图 5-51 显示按名称划分的 Responses 的数据透视表

| 行标签 | Responses 求和 | Responses 百分比 | 类型 | 月份 |
|---|---|---|---|---|
| Backbenches | 142,086 | 6.78% | | |
| Bigspaah | 53,813 | 1.79% | Facebook | 一月 |
| GoodTech | 83,123 | 2.77% | Pinterest | 二月 |
| IceCity | 166,711 | 5.55% | Twitter | 三月 |
| PixeLine | 180,139 | 6.00% | | 四月 |
| QuoVadis | 89,103 | 2.97% | | 五月 |
| QuoDex | 37,867 | 1.26% | | 六月 |
| QuoteFint | 90,725 | 3.02% | | 七月 |
| SaltTouch | 102,397 | 6.41% | | 八月 |
| SilverLine | 112,238 | 3.74% | | 九月 |
| Silverhgh | 206,954 | 6.89% | | 十月 |
| SinglesStitch | 165,808 | 5.52% | | 十一月 |
| Spandi-Ja | 350,935 | 11.69% | | 十二月 |
| Summer Days | 191,256 | 6.37% | | |
| Sunbeam | 176,761 | 5.85% | | |
| Transpond | 88,584 | 2.95% | | |
| TruePlanet | 123,144 | 4.10% | | |
| UniCare | 143,896 | 4.79% | | |
| V-High | 146,444 | 4.88% | | |
| QuaPond | 155,601 | 5.18% | | |

- 13. 保存工作簿，然后关闭它。

## 管理多个工作表和工作簿

## 汇总租金收入数据

### 目标

### 会话 6.1
- 创建工作表组
- 同时格式化和编辑多个工作表
- 创建对其他工作表的单元格引用
- 使用 3-D 引用汇总多个工作表中的信息
- 创建并打印工作表组

### 会话 6.2
- 创建指向另一个工作簿中数据的链接
- 创建工作簿引用
- 学习如何编辑链接

### 会话 6.3
- 在单元格中插入超链接
- 基于现有模板创建工作簿
- 创建自定义工作簿模板

## 案例 | Reveries Urban Centers

Reveries Urban Centers 是一家在密歇根州设有三个地点（杰克逊、弗林特和佩托斯基）的租赁机构。该机构专门从事空置零售空间的创新租赁，以满足其他社区需求，包括儿童保育中心、医疗诊所、宗教中心和音乐练习室，此外还有零售商店。Timothy Root 是首席运营官（COO）。Aubrette Caron 管理杰克逊租赁中心，Gordon Warren 管理佩托斯基租赁中心，Tammy Hernandez 管理弗林特租赁中心。

作为首席运营官，Timothy 负责分析所有地点的租金收入。每个租赁中心在一个工作簿中跟踪每个季度的租金金额和类型，该工作簿将发送给 Timothy 进行汇总和分析。Timothy 已收到来自所有三个地点过去一年的季度租金收入数据工作簿。你将在每个工作簿中创建一个汇总租金收入总额的工作表。

## 起始数据文件

- Flint.xlsx
- Michigan.xlsx
- Petosky.xlsx
- UCMemo.docx
- UCTotals.xlsx

- FlintMI.xlsx
- JacksonMI.xlsx
- Midland.xlsx
- NewUC.xlsx
- NewUCMemo.docx
- PetoskyMI.xlsx

- Tea.xlsx

- Barstow.xlsx
- Carlsbad.xlsx
- GoodieBag.xlsx
- SanDiego.xlsx

- RoomGroom.xlsx

- Delaware.xlsx
- ELSummary.xlsx
- ELSTemplate.xlsx
- Maryland.xlsx
- NewMD.xlsx
- Virginia.xlsx

