

## 绿色田野景观公司案例研究—第2部分

### 问题描述

绿色田野景观公司提供的另一项服务是出售常绿树，其价格按高度计算。客户可以选择“现款自提”方式购买树木，或者购买树木并安排配送，或者购买树木并同时安排配送和种植。表 4-13 列出了各选项的价格。你需要开发一个程序，使用购买的树木数量、树高以及配送和种植信息来生成客户发票。为简化程序，你可以假设客户购买的所有树木高度相同。

| 项目 | 价格 |
|---|---|
| 高度不足 3 英尺 | 39.00（含税） |
| 3 至 5 英尺高 | 69.00（含税） |
| 6 至 8 英尺高 | 99.00（含税） |
| 超过 8 英尺高 | 199.00（含税） |
| 仅配送（每棵树） | 20.00（每订单最多 100.00） |
| 配送 + 种植 | 树木成本的 50% |

### 程序设计

### 程序步骤

程序必须执行以下一般步骤：

- 1. 让用户输入购买的树木数量及其高度。
- 2. 让用户指示树木是否由绿色田野景观公司种植。
- 3. 如果不需要种植服务，让用户指示是否需要配送。
- 4. 计算树木总成本。
- 5. 计算种植和配送费用。
- 6. 计算所有费用的总和。
- 7. 打印一张账单，显示购买信息和所有费用。

### 名称常量

```
double PRICE_1 = 39.00
double PRICE_2 = 69.00
double PRICE_3 = 99.00
double PRICE_4 = 199.00
double PER_TREE_DELIVERY = 20.00
double MAX_DELIVERY = 100.00
```

### 将输入值的变量

```
int numTrees // Number of evergreen trees purchased
int height // Tree height to the nearest foot
char planted // Are trees to be planted?('Y'/'N')
char delivered // Are trees to be delivered?('Y'/'N')
```

### 将输出值的变量

```
double treeCost     // Cost of each tree
double totalTreeCost // Total price for all the trees
double deliveryCost  // Delivery cost for all the trees
double plantingCost  // Planting cost for all the trees
double totalCharges  // Total invoice amount
```

### 详细伪代码（包括实际变量名和所需计算）

```
Initialize deliveryCost and plantingCost to 0
Display screen heading
Input numTrees, height, planted
If planted = 'N'
    Input delivery
End If
If height < 3
    treeCost = PRICE_1
Else If height <= 5
    treeCost = PRICE_2
Else If height <= 8
    treeCost = PRICE_3
Else
    treeCost = PRICE_4
End If
totalTreeCost = numTrees * treeCost
If planted = 'Y'
    plantingCost = totalTreeCost / 2     // deliveryCost stays 0
Else If delivered = 'Y'
    If numTrees <= 5
        deliveryCost = PER_TREE_DELIVERY * numTrees
    Else
        deliveryCost = MAX_DELIVERY
    End If
End If
totalCharges = totalTreeCost + deliveryCost + plantingCost
Display invoice heading
Display numTrees, treeCost, totalTreeCost,
    deliveryCost, plantingCost, totalCharges
```

### 程序

检查伪代码的逻辑错误后，下一步是将伪代码扩展为最终程序。如程序 4-30 所示。

### 程序 4-30

```cpp
// This program is used by Green Fields Landscaping to
// create customer invoices for evergreen tree sales.
#include <iostream>
#include <iomanip>
using namespace std;

int main()
{
    const double PRICE_1 = 39.00,     // Set prices for different
                   PRICE_2 = 69.00,     // size trees
                   PRICE_3 = 99.00,
                   PRICE_4 = 199.00;

    const double PER_TREE_DELIVERY = 20.00, // Set delivery fees
                   MAX_DELIVERY = 100.00;

    int      numTrees,              // Number of evergreen trees purchased
           height;                 // Tree height to the nearest foot
    char   planted,                 // Are trees to be planted?('Y'/'N')
           delivered;              // Are trees to be delivered?('Y'/'N')
    double treeCost,                // Cost of a particular tree
           totalTreeCost,          // Total price for all the trees
           deliveryCost = 0.0,     // Delivery cost for all the trees
           plantingCost = 0.0,     // Planting cost for all the trees
           totalCharges;           // Total invoice amount

    // Display purchase screen and get purchase information
    cout << "      Green Fields Landscaping\n"
         << "      Evergreen Tree Purchase\n\n";
    cout << "Number of trees purchased: ";
    cin  >> numTrees;
    cout << "Tree height to the nearest foot: ";
    cin  >> height;
    cout << "Will Green Fields do the planting?(Y/N): ";
    cin  >> planted;

    if (!(planted == 'Y' || planted == 'y'))
    {
        cout << "Do you want the trees delivered?  (Y/N): ";
        cin >> delivered;
    }

    // Calculate costs
    if (height < 3)
        treeCost = PRICE_1;
    else if(height <= 5)
        treeCost = PRICE_2;
    else if(height <= 8)
        treeCost = PRICE_3;
    else
        treeCost = PRICE_4;

    totalTreeCost = numTrees * treeCost;

    if ((planted == 'Y') || (planted == 'y'))
        plantingCost = totalTreeCost / 2;
    else if((delivered == 'Y') || (delivered == 'y'))
        if (numTrees <= 5)
            deliveryCost = PER_TREE_DELIVERY * numTrees;
        else
            deliveryCost = MAX_DELIVERY;
    //else planting and delivery costs both remain 0.0
    totalCharges = totalTreeCost + deliveryCost + plantingCost;
    // Display information on the invoice
    cout << fixed << showpoint << setprecision(2);
    cout << "\n\n Green Fields Landscaping\n"
         << " Evergreen Tree Purchase\n\n";
    cout << setw(2) << numTrees << " trees @ $" << setw(6) << treeCost
         << " each = $" << setw(8) << totalTreeCost << endl;
    cout << "Delivery charge $" << setw(8) << deliveryCost << endl;
    cout << "Planting charge $" << setw(8) << plantingCost << endl;
    cout << " " << endl;
    cout << "Total Amount Due $" << setw(8) << totalCharges << endl << endl;
    return 0;
}
```

### 程序输出（示例输入以粗体显示）

```
Green Fields Landscaping
Evergreen Tree Purchase

Number of trees purchased: 4[Enter]
Tree height to the nearest foot: 7[Enter]
Will Green Fields do the planting?(Y/N): y[Enter]

Green Fields Landscaping
Evergreen Tree Purchase

4 trees @ $ 99.00 each =       $ 396.00
Delivery charge               $ 0.00
Planting charge               $ 198.00
Total Amount Due              $ 594.00
```

## 疯狂艾尔计算机商场案例研究

以下附加案例研究包含第4章介绍的材料的应用，可在本书的配套网站上找到。

疯狂艾尔是一家家用电脑零售商，其销售人员按佣金工作。佣金率根据销售金额而有所不同。本案例研究开发了一个程序，用于计算每月销售佣金，然后减去已预付给销售人员的任何款项，以计算月底应支付的剩余款项。该案例研究采用分支逻辑来确定正确的佣金率，包括问题定义、一般和详细伪代码设计，以及带有示例输出的最终运行程序。

## 4.16 汇总：算命先生

使用你在第3章中学到的rand()函数和本章中学到的if/else if语句，你现在可以创建一个简单的算命游戏。你的程序将首先要求用户输入他们未来想要从事的三个职业。然后程序将使用随机数来预测他们的未来。

### 程序 4-31

```cpp
// This program predicts the player's future using
// random numbers and an if/else if statement.
#include <iostream>
#include <string> // Needed to use strings
#include <cstdlib> // Needed for random numbers
using namespace std;

int main()
{
    // Strings to hold user entered careers
    string career1, career2, career3;

    int randomNum; // Will hold the randomly generated integer

    // "Seed" the random generator
    unsigned seed = time(0);
    srand(seed);
```

