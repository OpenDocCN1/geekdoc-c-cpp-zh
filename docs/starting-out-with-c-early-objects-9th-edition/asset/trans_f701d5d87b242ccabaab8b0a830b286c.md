

## 程序 4-28

```cpp
// This program demonstrates an enumerated data type.
#include <iostream>
using namespace std;

// Declare the enumerated type
enum Roster { Tom = 1, Sharon, Bill, Teresa, John };
// Sharon – John will be assigned default values 2–5.
int main()
{
    int who;

    cout << "This program will give you a student's birthday.\n";
    cout << "Whose birthday do you want to know?\n";
    cout << "1 = Tom\n";
    cout << "2 = Sharon\n";
    cout << "3 = Bill\n";
    cout << "4 = Teresa\n";
    cout << "5 = John\n";
    cin >> who;

    switch (who)
    {
        case Tom : cout << "\nTom's birthday is January 3.\n";
                   break;
        case Sharon: cout << "\nSharon's birthday is April 22.\n";
                     break;
        case Bill : cout << "\nBill's birthday is December 19.\n";
                    break;
        case Teresa: cout << "\nTeresa's birthday is February 2.\n";
                     break;
        case John : cout << "\nJohn's birthday is June 17.\n";
                    break;
        default : cout << "\nInvalid selection\n";
    }
    return 0;
}
```

### 程序输出（示例输入以粗体显示）

This program will give you a student's birthday.
Whose birthday do you want to know?
1 = Tom
2 = Sharon
3 = Bill
4 = Teresa
5 = John
2[Enter]
Sharon's birthday is April 22.

You will learn more about working with enumerated data types in later chapters.

## 检查点

### 4.42 找出以下声明中所有错误的地方。

```
enum Pet = { "dog", "cat", "bird", "fish" }
```

### 4.43 按照说明完成以下程序片段。

```
enum Paint { red, blue, yellow, green, orange, purple };
```

```
Paint color = green;
```

```
// Write an if/else statement that will print out "primary color"
// if color is red, blue, or yellow, and will print out
// "mixed color" otherwise. The if test should use a relational
// expression.
```

## 4.14 侧重于测试和调试：验证输出结果

概念：测试新创建或修改的程序时，必须仔细检查其产生的输出，以确保其正确。

一旦正在开发的程序已被设计、用编程语言编写，并发现可以无错误地编译和链接，就很容易得出它运行正确的结论。尤其是当它运行不中断并产生“合理”输出时更是如此。但是，仅仅因为程序运行并产生输出，并不意味着它是正确的。它可能仍然包含导致输出错误的逻辑错误。要确定程序是否实际运行正确，必须使用可预测输出的数据进行测试，并检查输出以确保其准确。

程序 4-29 运行并产生的输出起初可能看起来合理。但是，它包含一个导致产生错误输出的错误。

### 程序 4-29

```
1 // This program determines a client's total buffet luncheon cost
2 // when the number of guests and the per person cost are known.
3 // It contains a logic error.
4 #include <iostream>
5 #include <iomanip>
6 using namespace std;
7
8 const int ADULT_MEAL_COST = 6.25; // Child meal cost = 75% of this
```

（程序继续）

### 程序 4-29（续）

```
int main()
{
    int     numAdults,          // Number of guests ages 12 and older
           numChildren;         // Number of guests ages 2-11
    double  adultMealTotal,     // Cost for all adult meals
           childMealTotal,     // Cost for all child meals
           totalMealCost;

    // Get number of adults and children attending
    cout << "This program calculates total cost "
         << "for a buffet luncheon.\n";
    cout << "Enter the number of adult guests (age 12 and over): ";
    cin  >> numAdults;
    cout << "Enter the number of child guests (age 2–11): ";
    cin  >> numChildren;

    // Calculate meal costs
    adultMealTotal = numAdults * ADULT_MEAL_COST;
    childMealTotal = numChildren * ADULT_MEAL_COST * .75;
    totalMealCost  = adultMealTotal + childMealTotal;

    // Display total meal cost
    cout << fixed << showpoint << setprecision(2);
    cout << "\nTotal buffet cost is $" << totalMealCost << endl;
    return 0;
}
```

### 程序输出（示例输入以粗体显示）

This program calculates total cost for a buffet luncheon.
Enter the number of adult guests (age 12 and over): 92[Enter]
Enter the number of child guests (age 2–11): 4[Enter]

Total buffet cost is $570.00

乍一看，该程序似乎运行正确。成人每人收费为 $6.25，因此如果有 100 位成人客人，价格将是 $625。但只有 96 位客人，其中四位是儿童，因此费用应该更低。$570 听起来“差不多正确”。

但是，“差不多正确”并不是验证准确性的充分测试。如果程序使用输出更容易核对的数据运行，程序员就会很快发现存在错误。以下是使用更精心选择的示例数据对同一程序进行的另外两次运行的输出。

### 程序输出（不同示例输入以粗体显示）

This program calculates total cost for a buffet luncheon.
Enter the number of adult guests (age 12 and over): 1[Enter]
Enter the number of child guests (age 2–11): 0[Enter]

Total buffet cost is $6.00

### 程序输出（再次不同示例输入以粗体显示）

```
This program calculates total cost for a buffet luncheon.
Enter the number of adult guests (age 12 and over): 0[Enter]
Enter the number of child guests (age 2–11): 1[Enter]
Total buffet cost is $4.50
```

从这个输出可以看出，儿童餐费被正确计算为成人餐费的 75%，但成人餐费是错误的。对于一位成人，它显示为 $6.00，而应该是 $6.25。

要找到问题，程序员应确定哪些代码行最可能导致了问题。最可能的情况是：第 8 行中 ADULT_MEAL_COST 的初始化或存储有问题；第 14、16、27 和 29 行中 adultMealTotal 或 totalMealCost 的计算或存储有问题；或者第 33 行中 totalMealCost 的打印有问题。由于一份成人餐的费用错误地显示为整数美元金额，尽管它被格式化为浮点数显示，因此需要检查的事情之一是，所有需要保存浮点值的变量是否都定义为 float 或 double 类型。果然，尽管 adultMealTotal 和 totalMealCost 均已定义为 double，但名为常量 ADULT_MEAL_COST 被定义为 int。因此，用于初始化它的 6.25 在存储时被截断为 6。当将此命名常量的定义重写为

```
const double ADULT_MEAL_COST = 6.25;
```

并重新运行程序后，我们得到以下结果。

### 修订后程序的输出（示例输入以粗体显示）

```
This program calculates total cost for a buffet luncheon.
Enter the number of adult guests (age 12 and over): 1[Enter]
Enter the number of child guests (age 2–11): 0[Enter]
Total buffet cost is $6.25
```

现在这个错误已被发现并修复，程序是正确的。但是，应使用精心开发的测试用例进行额外测试，以确认这一结论。如何开发良好测试用例的主题将在下一章进一步讨论。

## 4.15 绿色田野景观案例研究——第 2 部分

### 问题描述

绿色田野景观（Green Fields Landscaping）提供的另一项服务是出售常青树，这些树木按高度定价。客户可以选择以“现金自提”方式购买树木，购买树木并配送，或者购买树木并同时配送和种植。表 4-13 列出了每种选择的价格。你被要求开发一个程序，使用购买的树木数量、树高以及配送和种植信息来生成客户发票。为简化程序，你可以假设客户购买的所有树木高度相同。

