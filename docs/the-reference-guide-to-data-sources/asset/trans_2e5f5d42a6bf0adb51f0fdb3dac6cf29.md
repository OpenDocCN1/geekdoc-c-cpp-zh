
“找到包含这些信息的表格吗？”这类数据参考问题。其他许多选项都是不言自明的，例如包含问题文本或更改所创建图表的类型。如果你对任何这些选项感到好奇，只需点击其名称即可获取更多信息。

例外的是“置信区间”。在我看来，为表格添加置信区间始终是个好主意。SDA 计算出的统计量都是估计值，并且带有误差范围。如果你处理的是小样本（如果你使用“筛选”选项来考察总体中的某个小子集——比方说，只考察居住在特拉华州的人，或者只考察拥有高级学位且年龄在 50 岁以上的人——就很容易出现这种情况），误差范围可能会相当大。将“置信区间”作为一个选项选中后，会（根据你的选择）在表格的每个单元格中添加 90%、95% 或 99% 的置信区间。这个以区间形式呈现的置信区间，能让你了解每个估计值的精确程度。

例如，我使用了通过 IPUMS 发布的 2011 年美国社区调查数据，来考察退休人员移居佛罗里达州墨西哥湾沿岸这一现象。当我只考察居住在开普科勒尔市（在该数据集中城市代码为“1000”）的 65–70 岁人群时，SDA 给出的估计结果是：这些老年人中有 91.4% 仍居住在他们一年前所住的同一所房子里；5.0% 在过去一年中从佛罗里达州内的另一所房子搬来；2.8% 从美国另一个州的房子搬来；0.7% 从国外搬来（见图 3 和图 4）。然而，这些估计值的 95% 置信区间很宽。例如，尽管估计结果是居住在开普科勒尔的 65–70 岁人群中有 2.8% 是在上一年从另一个州搬来的，但其 95% 置信区间为 1.0–8.1%。这意味着，真实数值——即如果你向每一位居住在开普科勒尔的 65–70 岁居民提出这个问题所得到的百分比——有 95% 的概率落在 1.0% 到 8.1% 之间，而有 5% 的概率低于 1.0% 或高于 8.1%。

![](img/58484c46d15e66650e4b9a3137f791c0_169_0.png)

图 3

请将其与为居住在整个佛罗里达州的 65–70 岁人群生成同样表格时的 95% 置信区间作比较。在这种情况下，估计值是 2.6%，但 95% 置信区间为 2.4–2.9%（见图 5）。即使是 99% 置信区间也仅为 2.3–3.0%。对于整个佛罗里达州，我们几乎可以完全确定地说，65–70 岁人口中去年从美国另一个州迁入佛罗里达州的比例在 2.3% 到 3.0% 之间。而对于开普科勒尔市，我们对真实百分比的把握要小得多。

| 2011 年 ACS 样本 | | | | | |
|---|---|---|---|---|---|
| 2013 年 1 月 14 日（周一 上午 09:30 CST） | | | | | |
| **变量** | | | | | |
| 角色 | 名称 | 标签 | 范围 | MD | 数据集 |
| 行 | migrate1 | 迁移状况，1 年 | 0-4 | | 1 |
| 权重 | perwt | 个人权重 | 1.00-2,471.00 | | 1 |
| 筛选 | age(65-70) | 年龄 | 0-95 | | 1 |
| 筛选 | city(1000) | 城市（=佛罗里达州开普科勒尔） | 0-7590 | | 1 |

| 频数分布 | | |
|---|---|---|
| 单元格包含：列百分比<br>置信区间（95%）<br>加权 N | 分布 | |
| migrate1 | 1：同一住所 | 91.4<br>(84.7-95.4)<br>11,684.0 |
| | 2：州内搬迁 | 5.0<br>(2.2-10.9)<br>643.0 |
| | 3：跨州搬迁 | 2.8<br>(1.0-8.1)<br>364.0 |
| | 4：一年前在国外 | .7<br>(0.1-6.0)<br>90.0 |
| | **列合计** | **100.0**<br>--<br>12,781.0 |

图 4

当你选定了所有想要的选项后，点击“运行表格”按钮来生成你的数据表。

| 2011 年 ACS 样本 | | | | | |
|---|---|---|---|---|---|
| 2013 年 1 月 14 日（周一 上午 09:33 CST） | | | | | |
| **变量** | | | | | |
| 角色 | 名称 | 标签 | 范围 | MD | 数据集 |
| 行 | migrate1 | 迁移状况，1 年 | 0-4 | | 1 |
| 权重 | perwt | 个人权重 | 1.00-2,471.00 | | 1 |
| 筛选 | age(65-70) | 年龄 | 0-95 | | 1 |
| 筛选 | statefip(12) | 州（FIPS 代码）（=佛罗里达州） | 1-56 | | 1 |

| 频数分布 | | |
|---|---|---|
| 单元格包含：列百分比<br>置信区间（95%）<br>加权 N | 分布 | |
| migrate1 | 1：同一住所 | 91.8<br>(91.3-92.2)<br>1,079,072.0 |
| | 2：州内搬迁 | 4.7<br>(4-5.1)<br>55,508.0 |
| | 3：跨州搬迁 | 2.6<br>(2.4-2.9)<br>30,824.0 |
| | 4：一年前在国外 | .9<br>(0.7-1.0)<br>10,142.0 |
| | **列合计** | **100.0**<br>--<br>1,175,546.0 |

图 5

## 索引

### A

- ACRL Numeric and Geospatial Data Services in Academic Libraries Interest Group，149
- 行政数据，5、11
- African Development Bank Group (AFDB)，18
- AfriPop，118
- Afrobarometer，135
- Agency for Healthcare Research and Quality (AHRQ)，106
- 汇总数据，4
- Air Facility System Search，39
- Air Quality System (AQS)，39
- AirBase，42
- AirCompare，39
- AirData，39
- *ALA Guide to Economics and Business Reference*，58
- ALFRED (Archival Federal Reserve Economic Data)，49
- Altinok, Nadir，97
- *America Votes*，123n1
- American Community Survey (ACS)，16、93、111–112、139、155、158
- American FactFinder，14、57、82
- American Housing Survey，81–82
- American National Election Studies (ANES)，133–134、155
- American Time Use Survey (ATUS)，113
- AmericasBarometer，136
- Annual Retail Trade Report，56
- Annual Services Report，56、60
- Annual Social and Economic (ASEC) supplement，112
- Annual Survey of Manufactures，14、56–57、62
- Annual Survey of Public Employment and Payroll，52
- Annual Survey of Public Pensions，52
- Annual Survey of State and Local Government Finances，14、52
- Annual Wholesale Trade Report，56
- ANSS Comprehensive Earthquake Catalog，32
- APA 指南，152–153
- AQS Data Mart，39
- Arab Barometer，135
- Arms Transfers Database，126
- 文章数据库，147–148
- Aruoba–Diebold–Scotti Business Conditions Index，49
- Asian Barometer，135
- Asian Development Bank，18、48–49
- AsiaPop，118
- Association of Southeast Asian Nations (ASEAN)，87
- ASTER，35
- Atlanta Journal-Constitution，134
- Atlas of U.S. Presidential Elections，123n1
- ATSR World Fire Atlas，35
- Australian Bureau of Statistics，59、114
- Australian Electoral Commission，123
- Australian Institute of Health and Welfare (AIHW)，109
- Australian National Data Service，152
- Australian Prudential Regulation Authority (APRA)，78–79
- Bureau of Labor Statistics (BLS)，7、14、65–68、111–113、116–117、149
- Bureau of Transportation Statistics (BTS)，7、137–138

### C

- Carbon Dioxide Information Analysis Center (CDIAC)，40–41
- Case, Karl，83
- CBS News Polls，136
- Census Bureau。参见 U.S. Census Bureau
- 农业普查，22
- 人口普查，5
- Center for Demography of Health and Aging，116
- Center for International Earth Science Information Network (CIESIN)，145
- Center for Latin American Studies, Georgetown University，122
- Center for Responsive Politics，120
- Center for Systemic Peace，127
- Centers for Disease Control (CDC)，103、106、113–114
- CEPALSTAT/Databases and Statistical Publications，18–19、138
- CESSDA Catalogue，134–135、136n1
- Charity Navigator，60
- Chicago Manual of Style，153
- Chinese In-Depth Fertility Surveys，116
- City of Chicago Data Portal，140
- 分类代码，6–7
- Climate Change Convention，41
- Climate.gov，38、40
- Columbia University，145
- ComCat，32
- Cometx，91
- Committee on Payment and Settlement Systems (CPSS)，78
- Commodity Trade Statistics Database (UNTSD)，48
- Computational Event Data System，131–132
- Comtrade Commodity Trade Statistics Database，88、89
- 置信区间，158

