

## 14. 赛跑

编写一个程序，询问三名跑步者的姓名以及他们各自完成比赛所用的时间。程序应显示谁获得了第一名、第二名和第三名。

*Input Validation: Only accept positive numbers for the times.*

## 15. 个人最佳

编写一个程序，询问一名撑杆跳高运动员的姓名，以及该运动员三次最佳跳跃的日期和跳高（以米为单位）。然后按高度顺序（最佳成绩在前）报告每次跳跃的日期和高度。

*Input Validation: Only accept values between 2.0 and 5.0 for the heights.*

## 16. 脂肪克数计算器

编写一个程序，询问食物中的卡路里数和脂肪克数。程序应显示来自脂肪的卡路里所占的百分比。如果来自脂肪的卡路里少于食物总卡路里的 30%，还应显示一条消息，指示该食物脂肪含量低。

One gram of fat has 9 calories, so
Calories from fat = fat grams * 9
The percentage of calories from fat can be calculated as
Calories from fat ÷ total calories

*Input Validation: Make sure the number of calories and fat grams are not less than 0. Also, the number of calories from fat cannot be greater than the total number of calories. If that happens, display an error message indicating that either the calories or fat grams were incorrectly entered.*

## 17. 谱分析

如果科学家知道电磁波的波长，就可以确定它是什么类型的辐射。编写一个程序，询问以米为单位的电磁波波长，然后根据下图显示该波是什么。（例如，波长为 1E-10 米的波将是 X 射线。）

![](img/cb50af9c16179642c9b2f83307a76847_250_0.png)

## 18. 声速

下表显示了空气、水和钢中声速的近似值。

| 介质 | 速度 |
| :--- | :--- |
| 空气 | 每秒 1,100 英尺 |
| 水 | 每秒 4,900 英尺 |
| 钢 | 每秒 16,400 英尺 |

编写一个程序，显示一个菜单，允许用户选择空气、水或钢。用户选择后，应提示输入声波在所选介质中将传播的距离。程序将显示所需时间。（将答案四舍五入到四位小数。）

*Input Validation: Check that the user has selected one of the available choices from the menu. Do not accept distances less than 0.*

## 19. 气体中的声速

当声音通过气体传播时，其速度主要取决于介质的密度。介质越不稠密，速度越快。下表显示了在 0 摄氏度时，声音通过二氧化碳、空气、氦气和氢气时的近似声速（单位：米/秒）。

| 介质 | 速度（米/秒） |
| :--- | :--- |
| 二氧化碳 | 258.0 |
| 空气 | 331.5 |
| 氦气 | 972.0 |
| 氢气 | 1,270.0 |

编写一个程序，显示一个菜单，允许用户选择这四种气体之一。选择后，用户应输入声音从源头传播到检测位置所用的秒数。程序随后应报告声源距检测位置有多远（以米为单位）。

*Input Validation: Check that the user has selected one of the available menu choices. Do not accept times less than 0 seconds or more than 30 seconds.*

## 20. 凝固点和沸点

下表列出了几种物质的凝固点和沸点。编写一个程序，提示用户输入一个温度，然后显示在该温度下会凝固的所有物质和会沸腾的所有物质。例如，如果用户输入 -20，程序应报告水在该温度下会凝固，氧气会沸腾。

| 物质 | 凝固点（°F） | 沸点（°F） |
| :--- | :--- | :--- |
| 乙醇 | -173 | 172 |
| 汞 | -38 | 676 |
| 氧气 | -362 | -306 |
| 水 | 32 | 212 |

## 21. 几何计算器

编写一个程序，显示以下菜单：

```
Geometry Calculator

1. Calculate the Area of a Circle
2. Calculate the Area of a Rectangle
3. Calculate the Area of a Triangle
4. Quit
```

Enter your choice (1-4):

如果用户输入 1，程序应询问圆的半径，然后显示其面积。使用以下公式：

```
area = πr²
```

Use 3.14159 for π and the radius of the circle for r. If the user enters 2, the program should ask for the length and width of the rectangle and then display the rectangle's area. Use the following formula:

```
area = length * width
```

If the user enters 3 the program should ask for the length of the triangle's base and its height, and then display its area. Use the following formula:

```
area = base * height * .5
```

If the user enters 4, the program should end.

Input Validation: Display an error message if the user enters a number outside the range of 1 through 4 when selecting an item from the menu. Do not accept negative values for the circle's radius, the rectangle's length or width, or the triangle's base or height.

## 22. 长途电话

长途运营商对电话通话收取以下费率：

| 通话开始时间 | 每分钟费率 |
| :--- | :--- |
| 00:00-06:59 | 0.12 |
| 07:00-19:00 | 0.55 |
| 19:01-23:59 | 0.35 |

编写一个程序，询问通话开始时间和通话分钟数，并显示费用。程序应要求以 HH.MM 形式输入浮点数时间。例如，07:00 将输入为 07.00，16:28 将输入为 16.28。

Input Validation: The program should not accept times that are greater than 23:59. Also, no number whose last two digits are greater than 59 should be accepted. Hint: Assuming num is a floating-point variable, the following expression will give you its fractional part:

```
num - static_cast<int>(num)
```

## 23. 互联网服务提供商

一家互联网服务提供商为其客户提供三种不同的订阅套餐：套餐 A：每月 9.95 美元提供 10 小时访问。额外小时每小时 2.00 美元。套餐 B：每月 14.95 美元提供 20 小时访问。额外小时每小时 1.00 美元。套餐 C：每月 19.95 美元提供无限访问。

编写一个程序来计算客户的月账单。它应询问客户购买了哪种套餐以及使用了多少小时。然后显示应付总额。

Input Validation: Be sure the user only selects package A, B, or C. Also, the number of hours used in a month cannot exceed 744.

## 24. 互联网服务提供商，第 2 部分

修改编程挑战 23 中的程序，使其还显示套餐 A 客户如果购买套餐 B 或 C 将节省多少钱，以及套餐 B 客户如果购买套餐 C 将节省多少钱。如果没有节省，则不应打印任何消息。

## 25. 互联网服务提供商，第 3 部分

30 天的月份有 720 小时，31 天的月份有 744 小时。2 月有 28 天，共 672 小时。通过要求用户输入月份（按名称），并验证输入的小时数不超过整个月的最大值，来增强互联网服务提供商程序的输入验证。以下是各月、天数和每月小时数的表格。

| 月份 | 天数 | 小时 |
|---|---|---|
| 一月 | 31 | 744 |
| 二月 | 28 | 672 |
| 三月 | 31 | 744 |
| 四月 | 30 | 720 |
| 五月 | 31 | 744 |
| 六月 | 30 | 720 |
| 七月 | 31 | 744 |
| 八月 | 31 | 744 |
| 九月 | 30 | 720 |
| 十月 | 31 | 744 |
| 十一月 | 30 | 720 |
| 十二月 | 31 | 744 |

## 循环和文件

| 节 | 标题 | 节 | 标题 |
|:---|:---|:---|:---|
| 5.1 | 自增和自减运算符 | 5.7 | 保持运行总计 |
| 5.2 | 循环简介：while 循环 | 5.8 | 软件工程聚焦：决定使用哪种循环 |
| 5.3 | 使用 while 循环进行输入验证 | 5.9 | 嵌套循环 |
| 5.4 | 计数器 | 5.10 | 使用文件进行数据存储 |
| 5.5 | do-while 循环 | 5.11 | 可选主题：中断和继续循环 |
| 5.6 | for 循环 | | |

### 5.1 自增和自减运算符

**概念：** ++ 和 -- 是对其操作数加 1 或减 1 的运算符。

To increment a value means to increase it by one, and to decrement a value means to decrease it by one. Both of the following statements increment the variable num.

```
num = num + 1;
num += 1;
```

And num is decremented in both of the following statements:

```
num = num - 1;
num -= 1;
```

