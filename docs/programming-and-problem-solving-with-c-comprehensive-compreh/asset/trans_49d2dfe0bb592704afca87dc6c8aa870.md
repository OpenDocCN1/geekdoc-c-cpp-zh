

捕获 MonthError
捕获 DayError
捕获 YearError
提示输入月份
读取月份

以下是驱动程序：

```
//**********************************************
// Test driver for class Date, which
// is the Date class with exception handling
//**********************************************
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
    while (month >= 0)
    {
        cout << "Enter day and year" << endl;
        cin >> day >> year;
        try
        {
            Date date1(month, day, year);
            cout << "Valid date." << endl;
        }
        catch (MonthError error)
        {
            cout << "Attempt to create date with invalid month." << endl;
        }
        catch (DayError error)
        {
            cout << "Attempt to create date with invalid day." << endl;
        }
        catch (YearError error)
        {
            cout << "Attempt to create date with invalid year." << endl;
        }
        cout << "Enter month. Negative month stops test." << endl;
        cin >> month;
    }
    return 0;
}
```

以下是输出

```
Enter month. Negative month stops test.
13
Enter day and year
1 2009
Attempt to create date with invalid month.
Enter month. Negative month stops test.
0
Enter day and year
1 2009
Attempt to create date with invalid month.
Enter month. Negative month stops test.
1
Enter day and year
0 2010
Attempt to create date with invalid day.
Enter month. Negative month stops test.
2
Enter day and year
29 2007
Attempt to create date with invalid day.
Enter month. Negative month stops test.
2
Enter day and year
29 2008
Valid date.
Enter month. Negative month stops test.
2
Enter day and year
30 2010
Attempt to create date with invalid day.
Enter month. Negative month stops test.
4
Enter day and year
31 1945
Attempt to create date with invalid day.
Enter month. Negative month stops test.
6
Enter day and year
31 2000
Attempt to create date with invalid day.
Enter month. Negative month stops test.
9
Enter day and year
31 2000
Attempt to create date with invalid day.
Enter month. Negative month stops test.
11
Enter day and year
31 2000
Attempt to create date with invalid day.
Enter month. Negative month stops test.
1
Enter day and year
30 1066
Attempt to create date with invalid year.
Enter month. Negative month stops test.
12
Enter day and year
25 2010
Valid date.
Enter month. Negative month stops test.
6
Enter day and year
3 2009
Valid date.
Enter month. Negative month stops test.
-1
```

## 问题求解案例研究

## 星船重量与平衡

问题：您所在的公司刚刚将一架 Beechcraft Starship-1 加入其企业机队。与任何飞机一样，飞行员必须知道起飞时装载飞机的总重量及其重心。如果飞机太重，将无法起飞。如果重心超出飞机规定的限制，可能无法控制。任何一种情况都可能导致坠机。您被要求编写一个程序，根据机组人员的数量和重量、乘客及其行李的数量和重量、壁柜内容物的重量以及燃油量，确定这架飞机的重量和重心。飞行员将使用该程序的输出来判断是否可以安全起飞。

以下是总重量和重心的公式：

```
totalWeight = (empty weight + Σ(crew * weight) + Σ(passenger * weight) + Σ(baggage) + closet + fuel * 6.7)
centerOfGravity = Σ(weights * distance from front of the plane) / totalWeight
```

头脑风暴初始类：问题中的名词为问题中的对象提供了起点。以下是它们的列表：公司

- 机队
- 飞机
- Beechcraft Starship-1
- 重心
- 飞行员
- 飞机重量
- 装载飞机
- 机组人员数量
- 乘客数量
- 机组人员
- 机组人员重量
- 乘客
- 乘客重量
- 行李重量
- 壁柜
- 燃油
- 到机头的距离
- 姓名
- 服务台

这个列表相当令人生畏。事实上，它包含一些我们不熟悉的对象，例如“重心”和“到机头的距离”。让我们先筛选此列表，然后再回去获取更多信息。

**筛选：** 公司和机队不是解决方案的一部分。飞机和 Beechcraft Starship-1 是同一对象。飞机有壁柜和燃油。这些不是对象，而是飞机的数值属性。飞行员、机组人员和乘客都是有姓名和重量的人。乘客有行李，行李有重量。服务台是负责处理的人员。我们还需要一个用户界面来代表服务台。

以下是筛选后的列表：

- 飞机
- 壁柜
- 燃油
- 行李
- 人员列表
- 姓名
- 重量
- 角色 {CREW, PASSENGER}
- 行李
- 用户界面

我们通常此时会为每个对象编写 CRC 卡。然而，在准备好这样做之前，我们需要更仔细地研究重心，因为我们可能需要更多信息。重心是每个重量乘以其到飞机机头的距离的总和除以总重量。重量乘以其到飞机机头的距离称为力矩臂或简称为力矩。

到机头的距离？我们需要知道每个乘客坐在哪里，壁柜在哪里，以及行李存放在哪里。我们回到 Starship-1 手册，找到以下表格：

| 装载站 | 到机头的距离（英寸） |
|---|---|
| 机组座位 | 143 |
| 第 1 排座位（2 个） | 219 |
| 第 2 排座位（2 个） | 265 |
| 第 3 排座位（2 个） | 295 |
| 第 4 排座位（2 个） | 341 |
| 壁柜 | 182 |
| 行李 | 386 |

![](img/bd41361c8cd4e736eeb035c1237fbe0f_1150_0.png)

手册还告诉我们，飞机有几个油箱，位于飞机的不同位置。随着燃油的加入，它会自动流入不同的油箱，因此随着油箱的充填，重心会发生变化。根据装入飞机的燃油量不同，计算机头到油箱“中心”距离有四个公式。下表列出了这些距离公式：

| 燃油加仑数（G） | 距离公式（D） |
|---|---|
| 0–59 | D = 314.6 × G |
| 60–360 | D = 305.8 + [–0.01233 × (G – 60)] |
| 361–520 | D = 303.0 + [0.12500 × (G – 361)] |
| 521–565 | D = 323.0 + [–0.04444 × (G – 521)] |

在最终确定设计之前，让我们进行一次场景演练。我们通常在确定类之后才执行此检查，但当前问题相当复杂，我们需要更好地了解正在发生的事情。

让我们从登机口代理当前所做的工作角度来看问题。她说她输入壁柜重量和燃油量。然后她输入机组人员的姓名和重量。随着乘客的到来，她输入他们的姓名、重量和行李重量，并分配排号。当所有乘客都上机后，登机口代理计算重量和重心。如果飞行员批准这些数字，她会打印出所有在机上人员的姓名，每个人都标记为机组人员或乘客。如果飞行员不批准重量和重心，航班将被中止。

乍一看，似乎有两种不同的方法来继续此设计。第一种方法是收集数据并将其存储到我们在第一次头脑风暴中列出的类中。在收集完所有数据后，可以计算总重量和重心。这种策略反映了登机口代理所做的工作。

然而，经过反思，我们发现需要保留的唯一数据是飞机上人员的姓名。所有其他数据都可以在输入时进行处理。因此，我们需要的唯一属性是重量的运行总和和力矩的运行总和。这种精简使设计变得简单得多。然而，我们需要一个用户界面来负责输入数据。

- 飞机
- 重量
- 力矩
- 人员列表
- 姓名
- 角色 { 'C', 'P' }
- 用户界面

现在我们准备好为类创建 CRC 卡了。重量和力矩只是运行总和。我们有一个 Name 类，因此不需要为 Name 创建 CRC 卡。Role 是 char 属性，而不是类。以下是 People 类的 CRC 卡，随后是该类的规范文件。

## People 类

| 类名：People | 父类： | |
| :--- | :--- | :--- |
| 职责 | 协作 | |
| 创建 Person(Name, Role) | Name | |
| GetName 返回 Name | | |
| GetRole 返回 Role | | |
| | | |

