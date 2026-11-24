

## 问题：

你的目标是通过计算斯基皮（Skippy）在给定时间段内可能出现的总面积，来帮助海滩巡逻队完成任务，已知他的喷气滑水艇的速度以及他将在喷气滑水艇上花费的时间。

假设海滩的海岸线完全笔直，可以用坐标平面上的x轴来建模。因此，所有y值为负的点都是海滩的一部分，所有y值为正的点都在水中。斯基皮总是从点(0, 0)出发，并可能从该点向水中任何方向前进。假设斯基皮在喷气滑水艇上的速度是恒定的。所以无论他是向上岸、向下岸，还是介于两者之间的任何方向行驶，他的喷气滑水艇速度都完全相同。设S为斯基皮在喷气滑水艇行驶时间内可能到达的半圆形区域。你的目标是确定S的面积。为了计算，假设π等于3.1415926535898。

## 输入：

由于斯基皮喜欢他的喷气滑水艇，他将在海滩上度过几天。第一行将包含一个正整数n（n < 100），描述斯基皮进入海洋的天数。接下来的n行每行包含两个正整数。这些行中的第一个正整数s，表示斯基皮喷气滑水艇的速度，单位是英里每小时。这些行中的第二个正整数m，表示斯基皮将骑行喷气滑水艇的分钟数。

## 输出：

对于海滩上的每一天，你将输出一个单行标题，格式如下：

Day k:

其中k是1到n之间的整数（包含1和n）。

其后跟一个空格，然后是以平方英里为单位、四舍五入到百分位（.005进位）的面积，即斯基皮在海滩上的那一天可能出现的位置。

## 示例输入：

```
2
30 60
5 120
```

## 示例输出：

```
Day 1: 1413.72
Day 2: 157.08
```

## 解决喷气滑水艇问题

在编写程序之前，让我们先考虑需要思考的主要步骤：

- 1) 我们必须先打开输入文件。
- 2) 然后，我们必须将输入案例的数量读入一个变量。
- 3) 接下来，必须设置一个循环来处理每个输入案例。
- 4) 在循环中，我们必须先读入该案例的两个信息。

这些前四个步骤与解决问题无关。相反，整个问题都在这个循环内部得到解决：

- 5) 我们必须计算斯基皮骑行喷气滑水艇的小时数。（分钟除以60，进行实数除法）
- 6) 然后我们必须计算他从海岸起始点能行驶多远。（距离 = 速率 × 时间）。
- 7) 最后，我们必须计算斯基皮可能去过的半圆的面积（面积 = 1/2 × π × 半径 × 半径）。

现在，让我们看看下一页上的程序。

```
// Arup Guha
// Written in class on 10/31/06 -- example problem from HS
// programming contest.

#include <stdio.h>

#define PI 3.1415926535898

int main() {

    FILE *ifp;

    // Open the input file.
    ifp = fopen("jetski.in", "r");

    int numcases;
    int day;
    fscanf(ifp, "%d", &numcases);

    // Process each case.
    for (day=1; day<=numcases; day++) {
        int mph, time;
        double radius;
        double area;

// Read in the data for this case.
fscanf(ifp, "%d%d", &mph, &time);

// This is how far Skippy can go in miles.
// We divide by 60 because the time was given in
// minutes and we need to convert to hours.
radius = mph*time/60.0;

// Semi-circle area.
area = .5*PI*radius*radius;

// Print the answer.
printf("Day %d: %.2f\n", day, area);
}

// Close the file!
fclose(ifp);
return 0;
}
```

## 卡库罗难题

文件名：kakuro

就像任何一对兄弟一样，蒂米的大哥经常欺负他。最近，蒂米被推进一个壁橱，里面有一个手电筒、一支笔和一个谜题。蒂米的大哥不会让他出壁橱，直到谜题被解开。不幸的是，蒂米从未见过这种谜题。它需要一组三个正个位数字之和等于目标值，并且每个数字必须唯一。蒂米需要你的帮助，这样他哥哥才会让他出去！

## 问题：

给定一个目标和以及三个正数字，确定这三个正数字是否唯一且之和等于目标。

## 输入：

输入将以一行一个单独的正整数n开始。在接下来的n行中，每行将有一个单独的正整数表示目标和，后面跟着三个单个正数字，每个数字之间用一个空格分隔。

## 输出：

对于每一行输入，确定这三个数字是否之和等于目标且唯一。如果是，则在单独一行上输出“恰当的三元组”，如果不是，则在单独一行上输出“糟糕的三元组”。

## 示例输入：

```
3
19 4 7 8
10 1 9 6
14 3 8 3
```

## 示例输出：

```
Proper triplet
Not a good triplet
Not a good triplet
```

## 解决卡库罗问题

再次，我们将有类似于解决其他问题的框架：

- 1. 我们必须先打开输入文件。
- 2. 然后，我们必须将输入案例的数量读入一个变量。
- 3. 接下来，必须设置一个循环来处理每个输入案例。
- 4. 在循环中，我们必须先读入该案例的三个信息。

为了解决每个案例，我们必须跟踪以下问题：

- 5. 确保这三个数字之和等于适当的目标。
- 6. 确保所有三个数字都不同。这意味着我们必须检查第一个和第二个是否不同，第一个和第三个是否不同，以及第二个和第三个是否不同。从逻辑上讲，我们必须检查所有三对以保证这三个数字互不相同。

如果存储这三个数字的变量是d1、d2和d3，目标存储在名为target的变量中，那么我们必须检查的条件是：

- 5. d1 + d2 + d3 == target
- 6. d1 != d2 && d1 != d3 && d2 != d3

在下面的解决方案中，为了清晰起见，引入了一个额外的变量sum，用于存储d1、d2和d3的和。

```
// Arup Guha
// Solution to kakuro problem from HS 2006 Prog Contest
// Written in COP 3223 on 10/31/06

#include <stdio.h>

int main() {

    FILE *ifp;

// Open the input file.
ifp = fopen("kakuro.in", "r");

int numcases, index;
fscanf(ifp, "%d", &numcases);

// Go through all the cases.
for (index=0; index<numcases; index++) {
    int target, d1, d2, d3, sum;

    // Read in all the input data for the case.
    fscanf(ifp, "%d%d%d%d", &target, &d1, &d2, &d3);
    sum = d1 + d2 + d3;

    // Sum of the digits match.
    if (sum == target) {
        // Digits are distinct.
        if (d1 != d2 && d1 != d3 && d2 != d3)
            printf("Proper triplet\n");
        // At least one digit is repeated.
        else
            printf("Not a good triplet\n");
    }

    // The sum doesn't match.
    else {
        printf("Not a good triplet\n");
    }
}

// Close the file.
fclose(ifp);
return 0;
}
```

## 示例：写入文件

考虑一种情况，你有一个输入文件，其中包含女童军小队中每个女童军卖出的饼干盒数的数据。在数据文件中，第一行存储小队中女孩的人数n，接下来的n行每行有两个由空格分隔的信息：小队中一个女孩的名字，后面跟着她卖出的饼干盒数。

为了更容易解读数据，你希望有一个可视化图表，其中每一行代表小队中的一个女孩，行的其余部分每卖出一盒饼干就有一个星号。本质上，当全部组合在一起时，这个图表将是一个条形图。

以下是示例输入文件：

```
5
Abby 6
Jane 4
Madison 12
Sarah 11
Zoe 8
```

对于这个输入文件，我们希望创建以下输出文件：

```
5
Abby      *****
Jane      ****
Madison   ************
Sarah     ***********
Zoe       ********
```

我们尚未在课堂上涵盖的一个细节是解决这个问题所必需的：如何读入、存储字符串并将其打印出来。字符串只是一系列字符，可以存储在字符数组中。由于我们尚未学习数组，目前，只需按如下方式定义字符数组：

```
char name[20];
```

20仅表示变量name可以容纳的最大字符串长度为19个字符。（这种多一的差异将在以后解释。）要从文件读入字符串到name中，只需按如下方式使用%s代码：

```
fscanf(ifp, "%s", name);
```

注意，我们不需要在name前面加&，因为从技术上讲，name已经是一个内存地址。我们还假设我们正在从由ifp指向的文件中读取。

下面的程序从按上述格式描述的输入文件“cookie.txt”读取，并将条形图输出写入名为“cookiegraph.txt”的文件。

```
#include <stdio.h>

int main() {
FILE *ifp, *ofp;
int numgirls, index, numboxes, stars;
char name[20];
```

