
### 显示 5.8 函数调用另一个函数（第 1 部分，共 2 部分）

```cpp
//Program to demonstrate a function calling another function.
#include <iostream>

void get_input(int& input1, int& input2);
//Reads two integers from the keyboard.

void swap_values(int& variable1, int& variable2);
//Interchanges the values of variable1 and variable2.

void order(int& n1, int& n2);
//Orders the numbers in the variables n1 and n2
//so that after the function call n1 <= n2.

void give_results(int output1, int output2);
//Outputs the values in output1 and output2.
//Assumes that output1 <= output2

int main()
{
    int first_num, second_num;

    get_input(first_num, second_num);
    order(first_num, second_num);
    give_results(first_num, second_num);
    return 0;
}

//Uses iostream:
void get_input(int& input1, int& input2)
{
    using namespace std;
    cout << "Enter two integers: ";
    cin >> input1 >> input2;
}

void swap_values(int& variable1, int& variable2)
{
    int temp;

    temp = variable1;
    variable1 = variable2;
    variable2 = temp;
}
```

### 显示 5.8 函数调用另一个函数（第 2 部分，共 2 部分）

```cpp
void order(int& n1, int& n2)
{
   if (n1 > n2)
      swap_values(n1, n2);
}
//Uses iostream:
void give_results(int output1, int output2)
{
   using namespace std;
   cout << "In increasing order the numbers are: "
      << output1 << " " << output2 << endl;
}
```

这些函数定义可以按任何顺序排列。

### 示例对话

Enter two integers: 10 5
In increasing order the numbers are: 5 10

## 前置条件和后置条件

编写函数声明注释的一个好方法是将其分解为两种信息，称为前置条件和后置条件。前置条件说明在调用函数时被假定为真。除非前置条件成立，否则不应使用该函数，也不能指望它能正确执行。后置条件描述函数调用的效果；也就是说，后置条件告诉在前置条件成立的情况下，函数执行后什么将为真。对于返回值的函数，后置条件将描述函数返回的值。对于更改某些参数变量值的函数，后置条件将描述对参数值所做的所有更改。

例如，显示 5.8 中所示函数 swap_values 的函数声明注释可以按以下格式编写：

```cpp
void swap_values(int& variable1, int& variable2);
//Precondition: variable1 and variable2 have been given
//values.
//Postcondition: The values of variable1 and variable2
//have been interchanged.
```

显示 5.2 中函数 celsius 的注释可以按以下格式编写：

```cpp
double celsius(double fahrenheit);
//Precondition: fahrenheit is a temperature expressed
//in degrees Fahrenheit.
//Postcondition: Returns the equivalent temperature
//expressed in degrees Celsius.
```

当唯一的后置条件是对返回值的描述时，程序员通常会省略“后置条件”一词。之前函数声明注释的一种常见且可接受的替代形式如下：

```cpp
//Precondition: fahrenheit is a temperature expressed
//in degrees Fahrenheit.
//Returns the equivalent temperature expressed in
//degrees Celsius.
```

前置条件和后置条件的另一个示例由以下函数声明给出：

```cpp
void post_interest(double& balance, double rate);
//Precondition: balance is a nonnegative savings
//account balance. rate is the interest rate
//expressed as a percent, such as 5 for 5%.
//Postcondition: The value of balance has been
//increased by rate percent.
```

要使用此函数，您不需要知道函数 post_interest 的定义，因此我们只提供了函数声明及其附带注释。

前置条件和后置条件不仅仅是总结函数行为的一种方法。它们应该是设计和编写函数的第一步。在设计程序时，您应该在开始设计函数如何执行之前，先指定每个函数的功能。特别是，应在开始设计函数体之前，先设计并写下函数声明注释和函数声明。如果您后来发现您的规范无法以合理的方式实现，您可能需要回退并重新思考函数应该做什么，但通过明确指定您认为函数应该做什么，您将最大限度地减少设计错误以及编写不适合当前任务的代码所浪费的时间。

有些程序员更喜欢在函数注释中不使用前置条件和后置条件这两个词。但是，无论您是否使用这些词，函数注释都应始终包含前置条件和后置条件信息。

## 案例研究 超市定价

此案例研究解决了一个非常简单的编程任务。对于如此简单的任务，它可能看起来包含了不必要的细节。但是，如果您在简单任务的背景下看到设计元素，您可以专注于学习它们，而不会被任何次要问题分散注意力。一旦您学习了这个简单案例研究中所展示的技术，您就可以将这些相同的技术应用于更复杂的编程任务。

## 问题定义

快购超市连锁店委托我们编写一个程序，根据合适的输入确定商品的零售价。他们的定价政策是：预计一周或更短时间内售出的任何商品加价 5%，预计在货架上停留超过一周的任何商品在批发价基础上加价 10%。请务必注意，5% 的低加价用于最多 7 天，而第 8 天加价将变为 10%。精确地知道程序应在何时从一种计算形式切换到另一种形式非常重要。

与往常一样，我们应该确保清楚地说明程序所需的输入和产生的输出。

## 输入

输入将包括商品的批发价格和预计售出商品所需的天数。

## 输出

输出将给出商品的零售价格。

## 问题分析

像许多简单的编程任务一样，这个任务可以分解为三个主要子任务：

- 1. 输入数据。
- 2. 计算商品的零售价格。
- 3. 输出结果。

这三个子任务将由三个函数实现。这三个函数由以下给出的函数声明及其附带注释描述。请注意，只有被函数更改的项目才是按引用传递的参数。其余形式参数是按值传递的参数。

```cpp
void get_input(double& cost, int& turnover);
//Precondition: User is ready to enter values correctly.
//Postcondition: The value of cost has been set to the
//wholesale cost of one item. The value of turnover has been
//set to the expected number of days until the item is sold.

double price(double cost, int turnover);
//Precondition: cost is the wholesale cost of one item.
//turnover is the expected number of days
//until sale of the item.
//Returns the retail price of the item.
```

```cpp
void give_output(double cost, int turnover, double price);
//Precondition: cost is the wholesale cost of one item;
// turnover is the expected number of days until sale of the item;
//Price is the retail price of the item.
//Postcondition: The values of cost, turnover, and price have
//been written to the screen.
```

既然我们有了函数头，编写程序的主体部分就很简单了：

```cpp
int main()
{
    double wholesale_cost, retail_price;
    int shelf_time;
    get_input(wholesale_cost, shelf_time);
    retail_price = price(wholesale_cost, shelf_time);
    give_output(wholesale_cost, shelf_time, retail_price);
    return 0;
}
```

尽管我们尚未编写函数体，也不知道函数的工作原理，但我们可以编写上述使用函数的代码。这就是过程抽象原则的含义。函数被视为黑盒。

## 算法设计

函数 get_input 和 give_output 的实现很简单。它们仅由几条 cin 和 cout 语句组成。函数 price 的算法由以下伪代码给出：

```
if turnover <= 7 days then
    return (cost +5% of cost);
else
    return (cost +10% of cost);
```

## 编码

该程序中使用了三个常数：5% 的低加价系数、10% 的高加价系数，以及作为阈值的 7 天预计货架停留时间（超过此阈值使用高加价）。由于如果公司决定更改其定价政策，这些常数可能需要更改以更新程序，因此我们在程序开头为这三个数字各声明了一个全局命名常数。带有 const 修饰符的声明如下：

```cpp
const double LOW_MARKUP = 0.05; //5%
const double HIGH_MARKUP = 0.10; //10%
const int THRESHOLD = 7; //Use HIGH_MARKUP if do not
//expect to sell in 7 days or less
```

函数 price 的函数体是将我们的算法从伪代码简单翻译成 C++ 代码：
