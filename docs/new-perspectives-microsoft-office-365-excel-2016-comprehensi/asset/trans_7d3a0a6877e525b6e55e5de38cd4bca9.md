

## 评审作业

There are no Data Files needed for the Review Assignment.
评审作业不需要数据文件。

Game Card also buys and resells used games and gaming supplies. Peter wants to use Excel to record recent used purchases made by the store. The workbook should list every item the company has ordered, provide information about the item, and calculate the total order cost. Complete the following:
Game Card 还购买并转售二手游戏和游戏用品。Peter 想使用 Excel 记录商店最近的二手采购。工作簿应列出公司订购的每一件商品，提供商品信息，并计算总订单成本。完成以下操作：

- 1. Create a new, blank workbook, and then save the workbook as Game List in the location specified by your instructor.
- 1. 创建一个新的空白工作簿，然后将工作簿另存为 Game List，保存位置由您的指定教师确定。
- 2. Rename the Sheet1 worksheet as Documentation, and then enter the data shown in Figure 1-42 in the specified cells.
- 2. 将 Sheet1 工作表重命名为 Documentation，然后在指定单元格中输入图 1-42 所示的数据。

### Figure 1-42 Documentation sheet data
### 图 1-42 Documentation 工作表数据

| Cell | Text |
| :--- | :--- |
| A1 | Game Card |
| A3 | Author |
| A4 | Date |
| A5 | Purpose |
| B3 | your name |
| B4 | current date |
| B5 | To record game acquisitions for Game Card |

| 单元格 | 文本 |
| :--- | :--- |
| A1 | Game Card |
| A3 | 作者 |
| A4 | 日期 |
| A5 | 用途 |
| B3 | 您的姓名 |
| B4 | 当前日期 |
| B5 | 记录 Game Card 的游戏采购 |

- 3. Set the font size of the title text in cell A1 to 28 points.
- 3. 将单元格 A1 中标题文本的字体大小设置为 28 磅。
- 4. Add a new worksheet after the Documentation sheet, and then rename the sheet as Game Purchases.
- 4. 在 Documentation 工作表之后添加一个新工作表，然后将工作表重命名为 Game Purchases。
- 5. In cell A1, enter the text Game Purchases. Set the font size of this text to 28 points.
- 5. 在单元格 A1 中输入文本 Game Purchases。将此文本的字体大小设置为 28 磅。
- 6. In cell A3, enter the text Date as the label. In cell B3, enter the date 4/3/2017.
- 6. 在单元格 A3 中输入文本 Date 作为标签。在单元格 B3 中输入日期 4/3/2017。
- 7. In the range A5:F10, enter the data shown in Figure 1-43.
- 7. 在区域 A5:F10 中输入图 1-43 所示的数据。

### Figure 1-43 Game list
### 图 1-43 游戏列表

| Purchase Number | Category | Manufacturer | Title | Players | Cost |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 83 | Strategy Game | Drebec Brothers | Secrets of Flight: Building an Airforce | 6 | $29.54 |
| 84 | Family Game | Parlour Vision | Brain Busters and Logic Gaming | 8 | $14.21 |
| 85 | Strategy Game | Aspect Gaming | Inspection Deduction | 3 | $18.91 |
| 86 | Party Game | Miller Games | Bids and Buys | 8 | $10.81 |
| 87 | Family Game | Aspect Gaming | Buzz Up | 4 | $21.43 |

| 采购编号 | 类别 | 制造商 | 标题 | 玩家数 | 成本 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 83 | 策略游戏 | Drebec Brothers | Secrets of Flight: Building an Airforce | 6 | $29.54 |
| 84 | 家庭游戏 | Parlour Vision | Brain Busters and Logic Gaming | 8 | $14.21 |
| 85 | 策略游戏 | Aspect Gaming | Inspection Deduction | 3 | $18.91 |
| 86 | 聚会游戏 | Miller Games | Bids and Buys | 8 | $10.81 |
| 87 | 家庭游戏 | Aspect Gaming | Buzz Up | 4 | $21.43 |

- 8. Insert cells into the range A5:A10, shifting the other cells to the right.
- 8. 向区域 A5:A10 插入单元格，将其他单元格向右移动。
- 9. In cell A5, enter Stock ID as the label. In cell A6, enter SG83 as the first Stock ID, and then type FG in cell A7, allowing Flash Fill to enter the remaining Stock IDs.
- 9. 在单元格 A5 中输入标签 Stock ID。在单元格 A6 中输入第一个库存 ID SG83，然后在单元格 A7 中键入 FG，允许快速填充输入其余库存 ID。
- 10. Set the width of column A to 12 characters, columns B through D to 18 characters, and column E to 25 characters.
- 10. 将列 A 的宽度设置为 12 个字符，列 B 到 D 的宽度设置为 18 个字符，列 E 的宽度设置为 25 个字符。
- 11. Wrap text in the range E6:E10 so that the longer game titles appear on multiple lines within the cells.
- 11. 在区域 E6:E10 中换行文本，以便较长的游戏标题在单元格内显示为多行。
- 12. Autofit the heights of rows 5 through 10.
- 12. 自动调整第 5 到 10 行的行高。
- 13. Move the game list in the range A5:G10 to the range A8:G13.
- 13. 将区域 A5:G10 中的游戏列表移动到区域 A8:G13。
- 14. In cell F15, enter TOTAL as the label. In cell G15, enter a formula with the SUM function to calculate the sum of the costs in the range G9:G13.
- 14. 在单元格 F15 中输入标签 TOTAL。在单元格 G15 中输入包含 SUM 函数的公式，以计算区域 G9:G13 中成本的总和。
- 15. In cell A4, enter Total Items as the label. In cell B4, enter a formula with the COUNT function to count the number of numeric values in the range G9:G13.
- 15. 在单元格 A4 中输入标签 Total Items。在单元格 B4 中输入包含 COUNT 函数的公式，以计算区域 G9:G13 中数值的数量。
- 16. In cell A5, enter Total Cost. In cell B5, enter a formula to display the value from cell G15.
- 16. 在单元格 A5 中输入 Total Cost。在单元格 B5 中输入公式以显示单元格 G15 的值。
- 17. In cell A6, enter Average Cost as the label. In cell B6, enter a formula that divides the total cost of the purchased games (listed in cell B5) by the number of games purchased (listed in cell B4).
- 17. 在单元格 A6 中输入标签 Average Cost。在单元格 B6 中输入公式，将购买游戏的总成本（单元格 B5 中列出）除以购买的游戏数量（单元格 B4 中列出）。
- 18. Add borders around each cell in the nonadjacent range A3:B6,A8:G13,F15:G15.
- 18. 为非相邻区域 A3:B6,A8:G13,F15:G15 中的每个单元格添加边框。
- 19. For the Game Purchases worksheet, change the page orientation to landscape and scale the worksheet to print on a single page for both the width and the height. If you are instructed to print, print the entire worksheet.
- 19. 对于 Game Purchases 工作表，将页面方向更改为横向，并将工作表缩放以在宽度和高度上均打印在单页上。如果指示打印，请打印整个工作表。
- 20. Display the formulas in the Game Purchases worksheet. If you are instructed to print, print the entire worksheet.
- 20. 显示 Game Purchases 工作表中的公式。如果指示打印，请打印整个工作表。
- 21. Save and close the workbook.
- 21. 保存并关闭工作簿。

## 案例问题 1

Data File needed for this Case Problem: Donation.xlsx
本案例问题所需的数据文件：Donation.xlsx

**Henderson Pediatric Care Center** Kari Essen is a fundraising coordinator for the Pediatric Care Center located in Henderson, West Virginia. Kari is working on a report detailing recent donations to the center and wants to enter this data into an Excel workbook. Complete the following:
**亨德森儿科护理中心** Kari Essen 是位于西弗吉尼亚州亨德森的儿科护理中心的筹款协调员。Kari 正在撰写一份关于该中心最近捐款的报告，并希望将这些数据输入 Excel 工作簿。完成以下操作：

- 1. Open the Donation workbook located in the Excel1 > Case1 folder included with your Data Files. Save the workbook as Donation List in the location specified by your instructor.
- 1. 打开数据文件中 Excel1 > Case1 文件夹包含的 Donation 工作簿。将工作簿另存为 Donation List，保存位置由您的指定教师确定。
- 2. In the Documentation sheet, enter your name in cell B3 and the date in cell B4.
- 2. 在 Documentation 工作表中，在单元格 B3 输入您的姓名，在单元格 B4 输入日期。
- 3. Increase the font size of the text in cell A1 to 28 points.
- 3. 将单元格 A1 中文本的字体大小增大到 28 磅。
- 4. Add a new sheet to the end of the workbook, and rename it as Donor List.
- 4. 在工作簿末尾添加一个新工作表，并将其重命名为 Donor List。
- 5. In cell A1 of the Donor List worksheet, enter Donor List as the title, and then set the font size to 28 points.
- 5. 在 Donor List 工作表的单元格 A1 中输入标题 Donor List，然后将字体大小设置为 28 磅。
- 6. In the range A6:H13, enter the donor information shown in Figure 1-44. Enter the ZIP code data as text rather than as numbers.
- 6. 在区域 A6:H13 中输入图 1-44 所示的捐赠者信息。将邮政编码数据作为文本而非数字输入。

### Figure 1-44 Donation list
### 图 1-44 捐款列表

| Last Name | First Name | Street | City | State | ZIP | Phone | Donation |
|---|---|---|---|---|---|---|---|
| Robert | Richards | 389 Felton Avenue | Miami | FL | 33127 | (305) 555-5685 | $150 |
| Barbara | Hopkins | 612 Landers Street | Caledonia | IL | 61011 | (815) 555-5865 | $75 |
| Daniel | Vaughn | 45 Lyman Street | Statesboro | GA | 30461 | (912) 555-8564 | $50 |
| Parker | Penner | 209 South Street | San Francisco | CA | 94118 | (415) 555-7298 | $250 |
| Kenneth | More | 148 7th Street | Newberry | IN | 47449 | (812) 555-8001 | $325 |
| Robert | Simmons | 780 10th Street | Houston | TX | 77035 | (713) 555-5266 | $75 |
| Donna | Futrell | 834 Kimberly Lane | Ropesville | TX | 79358 | (806) 555-6186 | $50 |

| 姓 | 名 | 街道 | 城市 | 州 | 邮编 | 电话 | 捐款 |
|---|---|---|---|---|---|---|---|
| Robert | Richards | 389 Felton Avenue | Miami | FL | 33127 | (305) 555-5685 | $150 |
| Barbara | Hopkins | 612 Landers Street | Caledonia | IL | 61011 | (815) 555-5865 | $75 |
| Daniel | Vaughn | 45 Lyman Street | Statesboro | GA | 30461 | (912) 555-8564 | $50 |
| Parker | Penner | 209 South Street | San Francisco | CA | 94118 | (415) 555-7298 | $250 |
| Kenneth | More | 148 7th Street | Newberry | IN | 47449 | (812) 555-8001 | $325 |
| Robert | Simmons | 780 10th Street | Houston | TX | 77035 | (713) 555-5266 | $75 |
| Donna | Futrell | 834 Kimberly Lane | Ropesville | TX | 79358 | (806) 555-6186 | $50 |

- 7. Set the width of columns A through D to 25 characters. Set the width of column G to 15 characters.
- 7. 将列 A 到 D 的宽度设置为 25 个字符。将列 G 的宽度设置为 15 个字符。
- 8. In cell A2, enter the text Total Donors. In cell A3, enter the text Total Donations. In cell A4, enter the text Average Donation.
- 8. 在单元格 A2 中输入文本 Total Donors。在单元格 A3 中输入文本 Total Donations。在单元格 A4 中输入文本 Average Donation。
- 9. In cell B2, enter a formula that counts how many numeric values are in the range H7:H13.
- 9. 在单元格 B2 中输入公式，计算区域 H7:H13 中有多少个数值。
- 10. In cell B3, enter a formula that calculates the sum of the donations in the range H7:H13.
- 10. 在单元格 B3 中输入公式，计算区域 H7:H13 中捐款的总和。
- 11. In cell B4, enter a formula that calculates the average donation by dividing the value in cell B3 by the value in cell B2.
- 11. 在单元格 B4 中输入公式，通过用单元格 B3 的值除以单元格 B2 的值来计算平均捐款。
- 12. Add borders around the nonadjacent range A2:B4,A6:H13.
- 12. 为非相邻区域 A2:B4,A6:H13 添加边框。
- 13. Set the page orientation of the Donor List to landscape.
- 13. 将 Donor List 的页面方向设置为横向。
- 14. Scale the worksheet to print on a single page for both the width and the height. If you are instructed to print the worksheet, print the Donor List sheet.
- 14. 将工作表缩放以在宽度和高度上均打印在单页上。如果指示打印工作表，请打印 Donor List 工作表。
- 15. Display the formulas in the Donor List worksheet. If you are instructed to print, print the worksheet.
- 15. 显示 Donor List 工作表中的公式。如果指示打印，请打印工作表。
- 16. Save and close the workbook.
- 16. 保存并关闭工作簿。

## 案例问题 2

Data File needed for this Case Problem: Balance.xlsx
本案例问题所需的数据文件：Balance.xlsx

**Scott Kahne Tool & Die** Cheryl Hippe is a financial officer at Scott Kahne Tool & Die, a manufacturing company located in Mankato, Minnesota. Every month the company publishes a balance sheet, a report that details the company's assets and liabilities. Cheryl asked you to create the workbook with the text and formulas for this report. Complete the following:
**Scott Kahne Tool & Die** Cheryl Hippe 是位于明尼苏达州曼卡托的制造公司 Scott Kahne Tool & Die 的财务主管。该公司每月发布一份资产负债表，这是一份详细列示公司资产和负债的报告。Cheryl 要求您创建包含此报告文本和公式的工作簿。完成以下操作：

- 1. Open the Balance workbook located in the Excel1 > Case2 folder included with your Data Files. Save the workbook as Balance Sheet in the location specified by your instructor.
- 1. 打开数据文件中 Excel1 > Case2 文件夹包含的 Balance 工作簿。将工作簿另存为 Balance Sheet，保存位置由您的指定教师确定。
- 2. In the Documentation sheet, enter your name in cell B3 and the date in cell B4.
- 2. 在 Documentation 工作表中，在单元格 B3 输入您的姓名，在单元格 B4 输入日期。
- 3. Go to the Balance Sheet worksheet. Set the font size of the title in cell A1 to 28 points.
- 3. 转到 Balance Sheet 工作表。将单元格 A1 中标题的字体大小设置为 28 磅。
- 4. In cell A2, enter the text Statement for March 2017.
- 4. 在单元格 A2 中输入文本 Statement for March 2017。
- 5. Set the width of columns A and E to 30 characters. Set the width of columns B, C, F, and G to 12 characters. Set the width of column D to 4 characters. (Hint: Hold down the Ctrl key as you click the column headings to select both adjacent and nonadjacent columns.)
- 5. 将列 A 和 E 的宽度设置为 30 个字符。将列 B、C、F 和 G 的宽度设置为 12 个字符。将列 D 的宽度设置为 4 个字符。（提示：单击列标题时按住 Ctrl 键，以选择相邻和非相邻列。）
- 6. Set the font size of the text in cells A4, C4, E4, and G4 to 18 points.
- 6. 将单元格 A4、C4、E4 和 G4 中文本的字体大小设置为 18 磅。
- 7. Set the font size of the text in cells A5, E5, A11, E11, A14, E15, A19, E20, and A24 to 14 points.
- 7. 将单元格 A5、E5、A11、E11、A14、E15、A19、E20 和 A24 中文本的字体大小设置为 14 磅。
- 8. Enter the values shown in Figure 1-45 in the specified cells.
- 8. 在指定单元格中输入图 1-45 所示的值。

### Figure 1-45 Assets and liabilities
### 图 1-45 资产和负债

| | Cell | Value |
|---|---|---|
| **Current Assets** | | |
| Cash | B6 | $123,000 |
| Accounts Receivable | B7 | $75,000 |
| Inventories | B8 | $58,000 |
| Prepaid Insurance | B9 | $15,000 |
| **Long-Term Investments** | | |
| Available Securities | B12 | $29,000 |
| **Tangible Assets** | | |
| Land | B15 | $49,000 |
| Building and Equipment | B16 | $188,000 |
| Less Accumulated Depreciation | B17 | -$48,000 |
| **Intangible Assets** | | |
| Goodwill | B20 | $148,000 |
| Other Assets | B22 | $14,000 |
| **Current Liabilities** | | |
| Accounts Payable | F6 | $62,000 |
| Salaries | F7 | $14,000 |
| Interest | F8 | $12,000 |
| Notes Payable | F9 | $38,000 |
| **Long-Term Liabilities** | | |
| Long-Term Notes Payable | F12 | $151,000 |
| Mortgage | F13 | $103,000 |
| **Stockholders' Equity** | | |
| Capital Stock | F16 | $178,000 |
| Retained Earnings | F17 | $98,000 |
| Comprehensive Income/Loss | F18 | -$5,000 |

| | 单元格 | 值 |
|---|---|---|
| **流动资产** | | |
| 现金 | B6 | $123,000 |
| 应收账款 | B7 | $75,000 |
| 存货 | B8 | $58,000 |
| 预付保险费 | B9 | $15,000 |
| **长期投资** | | |
| 可供出售证券 | B12 | $29,000 |
| **有形资产** | | |
| 土地 | B15 | $49,000 |
| 建筑物和设备 | B16 | $188,000 |
| 减：累计折旧 | B17 | -$48,000 |
| **无形资产** | | |
| 商誉 | B20 | $148,000 |
| 其他资产 | B22 | $14,000 |
| **流动负债** | | |
| 应付账款 | F6 | $62,000 |
| 薪资 | F7 | $14,000 |
| 利息 | F8 | $12,000 |
| 应付票据 | F9 | $38,000 |
| **长期负债** | | |
| 长期应付票据 | F12 | $151,000 |
| 抵押贷款 | F13 | $103,000 |
| **股东权益** | | |
| 股本 | F16 | $178,000 |
| 留存收益 | F17 | $98,000 |
| 综合收益/亏损 | F18 | -$5,000 |

- 9. In cell C9, enter a formula to calculate the sum of the Current Assets in the range B6:B9.
- 9. 在单元格 C9 中输入公式，计算区域 B6:B9 中流动资产的总和。
- 10. In cell C12, enter a formula to display the value of B12.
- 10. 在单元格 C12 中输入公式，显示单元格 B12 的值。
- 11. In cell C17, enter a formula to calculate the sum of the Tangible Assets in the range B15:B17.
- 11. 在单元格 C17 中输入公式，计算区域 B15:B17 中有形资产的总和。
- 12. In cells C20 and C22, enter formulas to display the values of cells B20 and B22, respectively.
- 12. 在单元格 C20 和 C22 中输入公式，分别显示单元格 B20 和 B22 的值。
- 13. In cell C24, enter a formula to calculate the total assets in the balance sheet by adding cells C9, C12, C17, C20, and C22. Set the font size of the cell to 14 points.
- 13. 在单元格 C24 中输入公式，通过相加单元格 C9、C12、C17、C20 和 C22 来计算资产负债表中的总资产。将单元格的字体大小设置为 14 磅。
- 14. In cell G9, enter a formula to calculate the sum of the Current Liabilities in the range F6:F9.
- 14. 在单元格 G9 中输入公式，计算区域 F6:F9 中流动负债的总和。
- 15. In cell G13, enter a formula to calculate the sum of the Long-Term Liabilities in the range F12:F13.
- 15. 在单元格 G13 中输入公式，计算区域 F12:F13 中长期负债的总和。
- 16. In cell G18, enter a formula to calculate the sum of the Stockholders' Equity in the range F16:F18.
- 16. 在单元格 G18 中输入公式，计算区域 F16:F18 中股东权益的总和。
- 17. In cell G20, calculate the Total Liabilities and Equity for the company by adding the values of cells G9, G13, and G18. Set the font size of the cell to 14 points.
- 17. 在单元格 G20 中，通过相加单元格 G9、G13 和 G18 的值来计算公司的总负债和权益。将单元格的字体大小设置为 14 磅。
- 18. Check your calculations. In a balance sheet the total assets (cell C24) should equal the total liabilities and equity (cell G20).
- 18. 检查您的计算。在资产负债表中，总资产（单元格 C24）应等于总负债和权益（单元格 G20）。
- 19. Set the page layout orientation to landscape and the Balance Sheet worksheet to print to one page for both the width and height.
- 19. 将页面布局方向设置为横向，并将 Balance Sheet 工作表设置为在宽度和高度上均打印一页。
- 20. Preview the worksheet on the Print screen in Backstage view, and then save and close the workbook.
- 20. 在后台视图的打印屏幕上预览工作表，然后保存并关闭工作簿。

