

```
{
  if (turnover <= THRESHOLD)
    return ( cost + (LOW_MARKUP * cost) );
  else
    return ( cost + (HIGH_MARKUP * cost) );
}
```

完整程序如显示 5.9 所示。

## 显示 5.9 超市定价（第 1 部分，共 2 部分）

```
1 //Determines the retail price of an item according to
2 //the pricing policies of the Quick-Shop supermarket chain.
3 #include <iostream>
4 const double LOW_MARKUP = 0.05; //%%
5 const double HIGH_MARKUP = 0.10; //%%
6 const int THRESHOLD = 7; //Use HIGH_MARKUP if not expected
7 //to sell in 7 days or less.
8 void introduction();
9 //Postcondition: Description of program is written on the screen.
10 //Precondition: User is ready to enter values correctly.
11 void get_input(double& cost, int& turnover);
12 //Precondition: User is ready to enter values correctly.
13 //Postcondition: The value of cost has been set to the
14 //wholesale cost of one item. The value of turnover has been
15 //set to the expected number of days until the item is sold.
16 double price(double cost, int turnover);
17 //Precondition: cost is the wholesale cost of one item.
18 //turnover is the expected number of days until sale of the item.
19 //Returns the retail price of the item.
20 void give_output(double cost, int turnover, double price);
21 //Precondition: cost is the wholesale cost of one item; turnover is the
22 //expected time until sale of the item; price is the retail price of the item.
23 //Postcondition: The values of cost, turnover, and price have been
24 //written to the screen.
25 int main()
26 {
27   double wholesale_cost, retail_price;
28   int shelf_time;
29   introduction();
30   get_input(wholesale_cost, shelf_time);
31   retail_price = price(wholesale_cost, shelf_time);
32   give_output(wholesale_cost, shelf_time, retail_price);
33   return 0;
34 }
//Uses iostream:
void introduction()
```

## 显示 5.9 超市定价（第 2 部分，共 2 部分）

```
{
    using namespace std;
    cout << "This program determines the retail price for\n"
    << "an item at a Quick-Shop supermarket store.\n";
}
//Uses iostream:
void get_input(double& cost, int& turnover)
{
    using namespace std;
    cout << "Enter the wholesale cost of item: $";
    cin >> cost;
    cout << "Enter the expected number of days until sold: ";
    cin >> turnover;
}
//Uses iostream:
void give_output(double cost, int turnover, double price)
{
    using namespace std;
    cout.setf(ios::fixed);
    cout.setf(ios::showpoint);
    cout.precision(2);
    cout << "Wholesale cost = $" << cost << endl
    << "Expected time until sold = "
    << turnover << " days" << endl
    << "Retail price = $" << price << endl;
}
//Uses defined constants LOW_MARKUP, HIGH_MARKUP, and THRESHOLD:
double price(double cost, int turnover)
{
    if (turnover < THRESHOLD)
    return ( cost + (LOW_MARKUP * cost) );
    else
    return ( cost + (HIGH_MARKUP * cost) );
}
```

### 示例对话

本程序确定 Quick-Shop 超市商店中商品的零售价。输入商品的批发成本：$1.21 输入预计售出天数：5 批发成本 = $1.21 预计售出时间 = 5 天 零售价 = $1.27

## 程序测试

程序测试中一项重要的技术是测试各种输入。我们所说的“一种”输入没有精确定义，但在实践中，通常很容易确定程序处理哪些类型的输入数据。就我们的超市程序而言，主要有两种输入：使用 5% 低加价的输入和使用 10% 高加价的输入。因此，我们应该至少测试一种情况，即商品预计在货架上停留少于 7 天，以及至少一种情况，即商品预计在货架上停留多于 7 天。

### 测试各种输入

另一种测试策略是测试边界值。不幸的是，边界值是另一个模糊概念。如果输入（测试）值是程序改变行为的值，则该值为边界值。例如，在我们的超市程序中，当预计货架停留时间为 7 天时，程序的行为会发生变化。因此，7 是一个边界值；程序对少于或等于 7 天的天数与大于 7 天的天数表现不同。因此，我们应该至少测试一种情况，即商品预计在货架上停留正好 7 天。通常，你还应该测试距离边界值一步的输入，因为你在确定边界位置时很容易差一。因此，你应该针对预计在货架上停留 6 天、7 天和 8 天的商品来测试你的程序。（这还要加上前一段中描述的测试输入，那些输入应远低于和远高于 7 天。）

### 测试边界值

## 自测练习

- 13. 函数定义能否出现在另一个函数定义的函数体内？
- 14. 函数定义能否包含对另一个函数的调用？
- 15. 重写显示 5.8 中函数 order 的函数声明注释，使其用前条件和后条件来表达。
- 16. 为预定义函数 sqrt 给出一个前条件和一个后条件，该函数返回其参数的平方根。

## 5.4 测试和调试函数

> “我看见了那个可怜虫——我所创造的那个可悲的怪物。”
>
> 玛丽·沃斯通克拉夫特·雪莱，《弗兰肯斯坦》

## 桩程序和驱动程序

每个函数都应作为程序其余部分之外的独立单元进行设计、编码和测试。这是自顶向下设计策略的精髓。当你将每个函数视为独立单元时，你就将一项大任务转化为一系列更小、更易管理的任务。但是，你如何在其预期程序之外测试一个函数呢？你需要编写一个特殊程序来进行测试。例如，显示 5.10 展示了一个用于测试函数 get_input 的程序，该函数曾在显示 5.9 的程序中使用。

## 显示 5.10 驱动程序（第 1 部分，共 2 部分）

```
1 //Driver program for the function get_input.
2 #include <iostream>
3 void get_input(double& cost, int& turnover);
4 //Precondition: User is ready to enter values correctly.
5 //Postcondition: The value of cost has been set to the
6 // wholesale cost of one item. The value of turnover has been
7 // set to the expected number of days until the item is sold.
8 int main()
9 {
10 using namespace std;
11 double wholesale_cost;
12 int shelf_time;
13 char ans;
14 cout.setf(ios::fixed);
15 cout.setf(ios::showpoint);
16 cout.precision(2);
17 do
18 {
19 get_input(wholesale_cost, shelf_time);
20 cout << "Wholesale cost is now $"
21 << wholesale_cost << endl;
22 cout << "Days until sold is now "
23 << shelf_time << endl;
24 cout << "Test again?"
25 << " (Type y for yes or n for no): ";
26 cin >> ans;
27 cout << endl;
28 } while (ans == 'y' || ans == 'Y');
29 return 0;
30 }
```

## 显示 5.10 驱动程序（第 2 部分，共 2 部分）

```
//Uses iostream:
void get_input(double& cost, int& turnover)
{
    using namespace std;
    cout << "Enter the wholesale cost of item: $";
    cin >> cost;
    cout << "Enter the expected number of days until sold: ";
    cin >> turnover;
}
```

### 示例对话

```
Enter the wholesale cost of item: $123.45
Enter the expected number of days until sold: 67
Wholesale cost is now $123.45
Days until sold is now 67
Test again? (Type y for yes or n for no): y
Enter the wholesale cost of item: $9.05
Enter the expected number of days until sold: 3
Wholesale cost is now $9.05
Days until sold is now 3
Test again? (Type y for yes or n for no): n
```

像这样的程序称为驱动程序。这些驱动程序是临时工具，可以非常简单。它们不需要花哨的输入例程。它们不需要执行最终程序将执行的所有计算。它们所需要做的就是以尽可能简单的方式（通常来自用户）获取函数参数的合理值，然后执行函数并显示结果。像显示 5.10 中所示程序那样的循环，将允许你在不同参数上重新测试函数，而无需重新运行程序。

如果你分别测试每个函数，你将发现程序中大部分错误。而且，你将找出哪些函数包含错误。如果你只测试整个程序，你可能会发现是否存在错误，但可能不知道错误在哪里。更糟的是，你可能认为你知道错误在哪里，但实际上是错的。

一旦你完全测试了一个函数，就可以将其用于其他函数的驱动程序中。每个函数都应该在它是唯一未测试函数的程序中进行测试。但是，在测试其他函数时使用完全测试过的函数是可以的。如果发现错误，你知道错误在未测试的函数中。例如，在使用显示 5.10 中的驱动程序完全测试函数 get_input 后，你可以将 get_input 用作驱动程序中的输入例程，以测试其余函数。

