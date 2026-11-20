

17. Samantha 和 Vikas 打算在一个新开发项目中购买房屋。在查看了各种户型后，他们喜欢的三种户型是殖民式、分层入口式和单层式。建筑商提供了这三种户型的基础价格和完工面积（平方英尺）。他们想知道每平方英尺价格最低的户型。编写一个程序，接受这三种户型的基础价格和完工面积（平方英尺）作为输入。程序输出每平方英尺价格最低的户型。

18. 判断一个人健康程度的一种方法是测量其体脂。确定女性和男性体脂的公式如下：

女性体脂公式：
A1 = (体重 x 0.732) + 8.987
A2 = 腕围（最丰满处） / 3.140
A3 = 腰围（脐部） x 0.157
A4 = 臀围（最丰满处） x 0.249
A5 = 前臂围（最丰满处） x 0.434
B = A1 + A2 – A3 – A4 + A5
体脂 = 体重 – B
体脂百分比 = 体脂 x 100 / 体重

男性体脂公式：
A1 = (体重 x 1.082) + 94.42
A2 = 腕围 x 4.15
B = A1 – A2
体脂 = 体重 – B
体脂百分比 = 体脂 x 100 / 体重

编写一个程序来计算一个人的体脂。

19. Ron 购买了若干英亩农场来种植和销售蔬菜。假设 Ron 最多想种植两种蔬菜。编写一个程序，提示 Ron 或用户执行以下操作：

- 1. 输入农场总面积（英亩）。
- 2. 用户想要种植的蔬菜数量（一或两种）。
- 3. 如果用户想种植两种蔬菜，则指定每种蔬菜使用的农场土地比例（百分比）。
- 4. 输入每英亩的种子成本、种植成本、施肥成本、人工成本。
- 5. 输入每英亩蔬菜的销售价格。
- 6. 输出总收入。
- 7. 输出盈亏。

20. 酒店租房的费用，例如每晚 100.00 美元。对于婚礼或会议等特殊场合，酒店提供如下特别折扣：如果预订的房间数量至少为 10 间，折扣为 10%；至少 20 间，折扣为 20%；至少 30 间，折扣为 30%。此外，如果预订天数至少为 3 天，则还有额外的 5% 折扣。编写一个程序，提示用户输入租一间房的费用、预订的房间数量、预订的天数以及销售税（百分比）。程序输出租一间房的费用、每间房的折扣百分比、预订的房间数量、预订的天数、房间总费用、销售税和总账单金额。您的程序必须使用适当的命名常量来存储各种折扣等特殊值。

21. 设 l 为 x-y 平面上的一条直线。如果 l 是垂直线，则其方程为 x = a，其中 a 为某个实数。假设 l 不是垂直线且其斜率为 m。那么 l 的方程为 y = mx + b，其中 b 为 y 截距。如果 l 经过点 (x0, y0)，则 l 的方程可以写成 y - y0 = m(x - x0)。如果 (x1, y1) 和 (x2, y2) 是 x-y 平面上的两点且 x1 ≠ x2，则通过这两点的直线的斜率为 m = (y2 - y1) / (x2 - x1)。编写一个程序，提示用户输入 x-y 平面上的两点。程序输出直线的方程，并使用 if 语句判断并输出该直线是垂直、水平、递增还是递减。如果 l 是非垂直线，则以 y = mx + b 的形式输出其方程。

22. 前 11 个质数整数是 2、3、5、7、11、13、17、19、23、29 和 31。1 到 1000（含）之间的正整数，除了前 11 个质数整数外，如果不能被 2、3、5、7、11、13、17、19、23、29 和 31 整除，则为质数。编写一个程序，提示用户输入 1 到 1000（含）之间的正整数，并输出该数是否为质数。如果该数不是质数，则输出前 11 个质数整数列表中能整除该数的所有数字。

## CONTROL STRUCTURES II (REPETITION)

IN THIS CHAPTER, YOU WILL:

- 1. 了解重复（循环）控制结构
- 2. 学习如何在程序中使用 while 循环
- 3. 探索如何构建和使用计数控制、哨兵控制、标志控制和 EOF 控制的重复结构
- 4. 学习如何在程序中使用 for 循环
- 5. 学习如何在程序中使用 do...while 循环
- 6. 考察 break 和 continue 语句
- 7. 发现如何形成和使用嵌套控制结构
- 8. 学习如何通过避免打补丁来避免错误
- 9. 学习如何调试循环

第 4 章讨论了如何将决策纳入程序。本章讨论了如何将重复纳入程序。

### 为什么需要重复？

David 需要降低胆固醇水平以保持身体健康并降低心脏病发作的风险，他希望通过定期锻炼来实现这一目标。他决定加入一家健身房，并在其他措施中，记录每次使用健身房时燃烧的卡路里数量。每周结束时，他希望确定每天燃烧的卡路里的平均数量。我们需要编写一个程序，David 可以使用该程序输入每天燃烧的卡路里数量，并得到每天燃烧的卡路里的平均数量作为输出。假设某一周每天燃烧的卡路里数量为：375、425、270、190、350、200 和 365。要计算每天燃烧的卡路里的平均数量，我们必须将这些数字相加，并将总和除以 7。根据我们迄今所学的知识，可以编写以下程序来计算每天燃烧的卡路里的平均数量。

```
#include <iostream>

using namespace std;

int main()
{
   int calBurnedDay1, calBurnedDay2, calBurnedDay3,
       calBurnedDay4, calBurnedDay5, calBurnedDay6,
       calBurnedDay7;

   int calBurnedInAWeek;

   cout << "Enter calories burned day 1: ";
   cin >> calBurnedDay1;
   cout << endl;
   cout << "Enter calories burned day 2: ";
   cin >> calBurnedDay2;
   cout << endl;
   cout << "Enter calories burned day 3: ";
   cin >> calBurnedDay3;
   cout << endl;
   cout << "Enter calories burned day 4: ";
   cin >> calBurnedDay4;
   cout << endl;
   cout << "Enter calories burned day 5: ";
   cin >> calBurnedDay5;
   cout << endl;
   cout << "Enter calories burned day 6: ";
   cin >> calBurnedDay6;
   cout << endl;
   cout << "Enter calories burned day 7: ";
   cin >> calBurnedDay7;
   cout << endl;
   calBurnedInAWeek = calBurnedDay1 + calBurnedDay2 + calBurnedDay3
       + calBurnedDay4 + calBurnedDay5 + calBurnedDay6
       + calBurnedDay7;
   cout << "Average number of calories burned each day: "
       << calBurnedInAWeek / 7 << endl;
   return 0;
}
```

示例运行：在此示例运行中，用户输入处于阴影区域。
输入第 1 天燃烧的卡路里：375
输入第 2 天燃烧的卡路里：425
输入第 3 天燃烧的卡路里：270
输入第 4 天燃烧的卡路里：190
输入第 5 天燃烧的卡路里：350
输入第 6 天燃烧的卡路里：200
输入第 7 天燃烧的卡路里：365
每天燃烧的卡路里的平均数量：310

可以看到，此程序要求我们声明七个变量来存储七个数字。现在如果 David 想确定一个月中每天燃烧的卡路里的平均数量，那么我们需要添加并平均大约 30 个数字，这将要求我们声明至少 30 个变量，在 cin 语句中再次列出它们，并且也许在输出语句中再次列出它们。这需要大量的行数和时间。此外，如果您想使用不同数量的值再次运行此程序，则必须重写程序。

接下来，让我们看看是否有更好的替代方案。我们想要相加的数字是：375、425、270、190、350、200 和 365。

考虑以下语句，其中 calBurnedInAWeek 和 calBurnedInOneDay 是 int 类型的变量。

- 1. calBurnedInAWeek = 0;
- 2. cin >> calBurnedInOneDay;
- 3. calBurnedInAWeek = calBurnedInAWeek + calBurnedInOneDay;

第一条语句将 calBurnedInAWeek 初始化为 0。接下来，让我们执行语句 2 和 3 三次。

