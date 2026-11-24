

捕获 MonthError
捕获 DayError
捕获 YearError
提示输入月份
读取月份

Here is the driver:

```
//*******************************************************************
// Test driver for class Date, which
// is the Date class with exception handling
//*******************************************************************
#include <iostream>
#include "Date.h"
using namespace std;
int main()
{
   int month;
   int day;
   int year;

   cout << "Enter month. Negative month stops test." << endl;
   cin >> month;
   while ( month >= 0 )
   {
      cout << "Enter day and year" << endl;
      cin >> day >> year;
      try
      {
         Date date1( month, day, year );
         cout << "Valid date." << endl;
      }
      catch ( MonthError error )
      {
         cout << "Attempt to create date with invalid month." << endl;
      }
      catch ( DayError error )
      {
         cout << "Attempt to create date with invalid day." << endl;
      }
      catch ( YearError error )
      {
         cout << "Attempt to create date with invalid year." << endl;
      }
      cout << "Enter month. Negative month stops test." << endl;
      cin >> month;
   }
   return 0;
}
```

## 软件维护案例研究：向 Date 类添加异常

Here is the output:

输入月份。输入负数月份停止测试。
13
输入日期和年份
1 2009
尝试使用无效月份创建日期。
输入月份。输入负数月份停止测试。
0
输入日期和年份
1 2009
尝试使用无效月份创建日期。
输入月份。输入负数月份停止测试。
1
输入日期和年份
0 2010
尝试使用无效日期创建日期。
输入月份。输入负数月份停止测试。
2
输入日期和年份
29 2007
尝试使用无效日期创建日期。
输入月份。输入负数月份停止测试。
2
输入日期和年份
29 2008
有效日期：
2008年2月29日
输入日期和年份
2
输入日期和年份
30 2010
尝试使用无效日期创建日期。
输入月份。输入负数月份停止测试。
4
输入日期和年份
31 1945
尝试使用无效日期创建日期。
输入月份。输入负数月份停止测试。
6
输入日期和年份
31 2000
尝试使用无效日期创建日期。
输入月份。输入负数月份停止测试。
9
输入日期和年份
31 2000
尝试使用无效日期创建日期。
输入月份。输入负数月份停止测试。
11
输入日期和年份
31 2000
尝试使用无效日期创建日期。
输入月份。输入负数月份停止测试。
1
输入日期和年份
30 1066
尝试使用无效年份创建日期。
输入月份。输入负数月份停止测试。
12
输入日期和年份
25 2010
有效日期。
输入月份。输入负数月份停止测试。
6
输入日期和年份
3 2009
有效日期。
输入月份。输入负数月份停止测试。
-1

## 问题求解案例研究

### 星船重量与平衡

**问题：** 你所在的公司刚刚将一架 Beechcraft Starship-1 加入其企业机队。与任何飞机一样，飞行员必须知道起飞时装载飞机的总重量及其重心。如果飞机太重，就无法起飞。如果重心超出飞机规定的限制，可能无法控制。任何一种情况都可能导致坠机。你被要求编写一个程序，根据机组人员的数量和体重、乘客及其行李的数量和体重、壁橱内容物的重量以及燃油量，来确定这架飞机的重量和重心。飞行员将使用该程序的输出来判断起飞是否安全。

以下是总重量和重心的公式：
totalWeight = (empty weight + $\Sigma$(crew * weight) + $\Sigma$(passenger * weight)
+ $\Sigma$(baggage) + closet + fuel * 6.7)
centerOfGravity = $\Sigma$(weights * distance from front of the plane) / totalWeight

初步类头脑风暴：问题中的名词为问题中的对象提供了起点。以下是它们的列表：
- Company
- Fleet
- Aircraft
- Beechcraft Starship-1
- Center of gravity
- Pilot
- Weight of plane
- Loaded plane
- Number of crew members
- Number of passengers
- Crew member
- Weight of crew member
- Passenger
- Weight of passenger
- Weight of luggage
- Closet
- Fuel
- Distance from front of plane
- Names
- Service desk

这个列表相当令人生畏。事实上，它包含一些我们不熟悉的对象，例如“重心”和“距飞机前部的距离”。让我们先筛选这个列表，然后再回去获取更多信息。

筛选：公司和机队不是解决方案的一部分。Aircraft 和 Beechcraft Starship-1 是同一个对象。飞机有一个壁橱和燃油。这些不是对象，而是飞机的数值属性。飞行员、机组人员和乘客都是有姓名且有体重的人。乘客有行李，行李有重量。服务台是负责处理的人员。我们还需要一个用户界面来代表服务台。
以下是筛选后的列表：

- Aircraft
- Closet
- Fuel
- Luggage
- List of people
- Name
- Weight
- Role (CREW, PASSENGER)
- Luggage
- User interface

我们通常此时会为每个对象编写 CRC 卡片。然而，在准备好这样做之前，我们需要更仔细地研究重心，因为我们可能需要更多信息。重心是每个重量乘以其距飞机前部的距离的总和，除以总重量。重量乘以其距飞机前部的距离称为力矩臂或简称力矩。

距飞机前部的距离？我们需要知道每个乘客坐在哪里，壁橱在哪里，以及行李存放在哪里。我们回到 Starship-1 手册，找到以下表格：

| 装载站 | 距机头距离（英寸） |
|---|---|
| 机组座位 | 143 |
| 第1排座位（2） | 219 |
| 第2排座位（2） | 265 |
| 第3排座位（2） | 295 |
| 第4排座位（2） | 341 |
| 壁橱 | 182 |
| 行李 | 386 |

![](img/072322c3be4443731901ac3fb2a79d1a_894_0.png)

手册还告诉我们，飞机有几个油箱，位于飞机的不同位置。随着燃油的加入，它会自动流入不同的油箱，因此随着油箱的填充，重心会发生变化。根据加入飞机的燃油量，有四个公式用于计算从机头到油箱“中心”的距离。以下表格列出了这些距离公式：

| 燃油加仑数（G） | 距离公式（D） |
|---|---|
| 0–59 | D = 314.6 x G |
| 60–360 | D = 305.8 + [–0.01233 x (G – 60)] |
| 361–520 | D = 303.0 + [0.12500 x (G – 361)] |
| 521–565 | D = 323.0 + [–0.04444 x (G – 521)] |

## 问题求解案例研究

在最终确定设计之前，让我们进行一次场景演练。我们通常在确定类之后再执行此检查，但我们当前的问题相当复杂，我们需要更好地了解正在发生的事情。

让我们从登机口代理当前的工作角度来看这个问题。她说她输入壁橱重量和燃油量。然后她输入机组人员的姓名和体重。随着乘客的到来，她输入他们的姓名、体重和行李重量，并分配排号。当所有乘客都上机后，登机口代理计算重量和重心。如果飞行员批准这些数字，她会打印出所有在机上人员的姓名，每个人都标记为机组人员或乘客。如果飞行员不批准重量和重心，航班将被中止。

乍一看，继续此设计似乎有两种截然不同的方法。第一种选择是收集数据并将其存储到我们在第一次头脑风暴中列出的类中。收集所有数据后，可以计算总重量和重心。这种策略反映了登机口代理所做的工作。

然而，经过反思，我们发现需要保留的唯一数据是飞机上所有人员的姓名。其他所有数据都可以在输入时进行处理。因此，我们需要的唯一属性是重量的运行总和和力矩的运行总和。这种精简使设计更加简单。然而，我们确实需要一个负责输入数据的用户界面。

- Aircraft
- Weight
- Moment
- List of people
- Name
- Role ('C', 'P')
- User interface

现在我们准备为类创建 CRC 卡片。重量和力矩只是运行总和。我们有一个 Name 类，因此不需要为 Name 制作 CRC 卡片。Role 是 char 属性，而不是类。以下是 People 类的 CRC 卡片，随后是该类的规格文件。

## People 类

| 类名：People | 父类： |
| :--- | :--- |
| 职责 | 协作 |
| 创建 Person(Name, Role) | Name |
| GetName 返回 Name | |
| GetRole 返回 Role | |
| | |

