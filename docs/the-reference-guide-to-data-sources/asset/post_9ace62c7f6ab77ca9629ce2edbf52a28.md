
find a table with this information?” type of data reference question. Many of the other options are self-explanatory, such as including the question text or changing the type of chart created. If you are curious about any of these options, just click on its name to get more information.

The exception is “Confidence interval.” In my opinion, it is always a good idea to add the confidence interval to your table. The statistics calculated by SDA are estimates, and they come with a margin of error. If you are working with a small sample (which can easily happen if you use the “filter” option to examine a small subset of the population—say, only people living in Delaware, or only people over age 50 with advanced degrees), the margin of error can be quite large. Selecting “confidence interval” as an option adds (depending on your selection) the 90%, 95%, or 99% confidence interval to each cell in the table. This confidence interval, which is presented as a range, gives you information about the precision of each estimate.

For example, I used data from the 2011 American Community Survey, as disseminated through IPUMS, to examine the phenomenon of retirees moving to Florida’s gulf coast. When I looked only at people age 65–70 who lived in the city of Cape Coral (which has a city code of “1000” in this data set), SDA produced an estimate that 91.4 percent of those senior citizens are living in the same house they lived in one year ago; 5.0 percent had moved from another house in Florida in the past year; 2.8 percent had moved from a house in a different state in the United States, and 0.7 percent had moved from a foreign country (see figures 3 and 4). However, the 95% confidence intervals for those estimates are wide. For example, although the estimate is that 2.8 percent of the 65–70-year-olds living in Cape Coral had moved there from another state in the previous year, the 95% confidence interval is 1.0–8.1 percent. That means that there is a 95 percent chance that the true figure—the percentage you would find if you asked this question of every single 65–70-year-old living in Cape Coral—is somewhere between 1.0 and 8.1 percent, and a 5 percent chance that the true figure is less than 1.0 percent or greater than 8.1 percent.

![](img/58484c46d15e66650e4b9a3137f791c0_169_0.png)

FIGURE 3

Compare this to the 95% confidence interval if one generates the same table for people age 65–70 living in the entire state of Florida. In this case, the estimate is 2.6 percent, but the 95% confidence interval is 2.4–2.9 percent (see figure 5). Even the 99% confidence interval is only 2.3–3.0 percent. For the entire state of Florida, we can say with near-complete confidence that the percentage of the population age 65–70 who moved from another U.S. state to Florida last year is between 2.3 and 3.0 percent. For the city of Cape Coral, we can be much less confident about the true percentage.

| 2011 ACS sample | | | | | |
|---|---|---|---|---|---|
| Jan 14, 2013 (Mon 09:30 AM CST) | | | | | |
| **Variables** | | | | | |
| Role | Name | Label | Range | MD | Dataset |
| Row | migrate1 | Migration status, 1 year | 0-4 | | 1 |
| Weight | perwt | Person weight | 1.00-2,471.00 | | 1 |
| Filter | age(65-70) | Age | 0-95 | | 1 |
| Filter | city(1000) | City(=Cape Coral, FL) | 0-7590 | | 1 |

| Frequency Distribution | | |
|---|---|---|
| Cells contain: Column percent<br>Confidence intervals (95 percent)<br>Weighted N | Distribution | |
| migrate1 | 1: Same house | 91.4<br>(84.7-95.4)<br>11,684.0 |
| | 2: Moved within state | 5.0<br>(2.2-10.9)<br>643.0 |
| | 3: Moved between states | 2.8<br>(1.0-8.1)<br>364.0 |
| | 4: Abroad one year ago | .7<br>(0.1-6.0)<br>90.0 |
| | **COL TOTAL** | **100.0**<br>--<br>12,781.0 |

FIGURE 4

When you have selected all the options you want, click the “Run the Table” button to create your data table.

| 2011 ACS sample | | | | | |
|---|---|---|---|---|---|
| Jan 14, 2013 (Mon 09:33 AM CST) | | | | | |
| **Variables** | | | | | |
| Role | Name | Label | Range | MD | Dataset |
| Row | migrate1 | Migration status, 1 year | 0-4 | | 1 |
| Weight | perwt | Person weight | 1.00-2,471.00 | | 1 |
| Filter | age(65-70) | Age | 0-95 | | 1 |
| Filter | statefip(12) | State (FIPS code)(=Florida) | 1-56 | | 1 |

| Frequency Distribution | | |
|---|---|---|
| Cells contain: Column percent<br>Confidence intervals (95 percent)<br>Weighted N | Distribution | |
| migrate1 | 1: Same house | 91.8<br>(91.3-92.2)<br>1,079,072.0 |
| | 2: Moved within state | 4.7<br>(4-5.1)<br>55,508.0 |
| | 3: Moved between states | 2.6<br>(2.4-2.9)<br>30,824.0 |
| | 4: Abroad one year ago | .9<br>(0.7-1.0)<br>10,142.0 |
| | **COL TOTAL** | **100.0**<br>--<br>1,175,546.0 |

FIGURE 5

## Index

### A

- ACRL Numeric and Geospatial Data Services in Academic Libraries Interest Group, 149
- administrative data, 5, 11
- African Development Bank Group (AFDB), 18
- AfriPop, 118
- Afrobarometer, 135
- Agency for Healthcare Research and Quality (AHRQ), 106
- aggregate data, 4
- Air Facility System Search, 39
- Air Quality System (AQS), 39
- AirBase, 42
- AirCompare, 39
- AirData, 39
- *ALA Guide to Economics and Business Reference*, 58
- ALFRED (Archival Federal Reserve Economic Data), 49
- Altinok, Nadir, 97
- *America Votes*, 123n1
- American Community Survey (ACS), 16, 93, 111–112, 139, 155, 158
- American FactFinder, 14, 57, 82
- American Housing Survey, 81–82
- American National Election Studies (ANES), 133–134, 155
- American Time Use Survey (ATUS), 113
- AmericasBarometer, 136
- Annual Retail Trade Report, 56
- Annual Services Report, 56, 60
- Annual Social and Economic (ASEC) supplement, 112
- Annual Survey of Manufactures, 14, 56–57, 62
- Annual Survey of Public Employment and Payroll, 52
- Annual Survey of Public Pensions, 52
- Annual Survey of State and Local Government Finances, 14, 52
- Annual Wholesale Trade Report, 56
- ANSS Comprehensive Earthquake Catalog, 32
- APA guidelines, 152–153
- AQS Data Mart, 39
- Arab Barometer, 135
- Arms Transfers Database, 126
- article databases, 147–148
- Aruoba–Diebold–Scotti Business Conditions Index, 49
- Asian Barometer, 135
- Asian Development Bank, 18, 48–49
- AsiaPop, 118
- Association of Southeast Asian Nations (ASEAN), 87
- ASTER, 35
- Atlanta Journal-Constitution, 134
- Atlas of U.S. Presidential Elections, 123n1
- ATSR World Fire Atlas, 35
- Australian Bureau of Statistics, 59, 114
- Australian Electoral Commission, 123
- Australian Institute of Health and Welfare (AIHW), 109
- Australian National Data Service, 152
- Australian Prudential Regulation Authority (APRA), 78–79
- Bureau of Labor Statistics (BLS), 7, 14, 65–68, 111–113, 116–117, 149
- Bureau of Transportation Statistics (BTS), 7, 137–138

### C

- Carbon Dioxide Information Analysis Center (CDIAC), 40–41
- Case, Karl, 83
- CBS News Polls, 136
- Census Bureau. See U.S. Census Bureau
- Census of Agriculture, 22
- censuses, 5
- Center for Demography of Health and Aging, 116
- Center for International Earth Science Information Network (CIESIN), 145
- Center for Latin American Studies, Georgetown University, 122
- Center for Responsive Politics, 120
- Center for Systemic Peace, 127
- Centers for Disease Control (CDC), 103, 106, 113–114
- CEPALSTAT/Databases and Statistical Publications, 18–19, 138
- CESSDA Catalogue, 134–135, 136n1
- Charity Navigator, 60
- Chicago Manual of Style, 153
- Chinese In-Depth Fertility Surveys, 116
- City of Chicago Data Portal, 140
- classification codes, 6–7
- Climate Change Convention, 41
- Climate.gov, 38, 40
- Columbia University, 145
- ComCat, 32
- Cometx, 91
- Committee on Payment and Settlement Systems (CPSS), 78
- Commodity Trade Statistics Database (UNTSD), 48
- Computational Event Data System, 131–132
- Comtrade Commodity Trade Statistics Database, 88, 89
- confidence interval, 158
