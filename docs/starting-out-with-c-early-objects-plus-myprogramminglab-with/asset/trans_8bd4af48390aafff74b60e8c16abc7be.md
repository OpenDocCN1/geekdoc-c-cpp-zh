

## 程序 3-35（带空手迹图表）（续）

```
Program Output with Example Input Shown in Bold
Enter the first number: 10[Enter]
Enter the second number: 20[Enter]
Enter the third number: 30[Enter]
The average is 40
```

请注意，程序可以运行，但显示的平均值不正确。10、20 和 30 的正确平均值是 20，而不是 40。为了找到错误，我们将手动跟踪程序。

手动跟踪程序时，你需要逐条执行每条语句，观察正在进行的操作，然后记录语句执行后变量的内容。手动跟踪完成后，图表将如下所示。我们在图表中尚未知道变量内容的位置写上了问号。

## 程序 3-35（带填充手迹图表）

```
// This program computes and displays the average of three numbers
// entered by the user. However, it contains a bug. Can you find it?
#include <iostream>
using namespace std;

int main()
{
   double num1, num2, num3, avg;

   cout << "Enter the first number: ";
   cin >> num1;
   cout << "Enter the second number: ";
   cin >> num2;
   cout << "Enter the third number: ";
   cin >> num3;
   avg = num1 + num2 + num3 / 3;
   cout << "The average is " << avg << endl;
   return 0;
}
```

| num1 | num2 | num3 | avg |
| :--- | :--- | :--- | :--- |
| ? | ? | ? | ? |
| ? | ? | ? | ? |
| 10 | ? | ? | ? |
| 10 | ? | ? | ? |
| 10 | 20 | ? | ? |
| 10 | 20 | ? | ? |
| 10 | 20 | 30 | ? |
| 10 | 20 | 30 | 40 |
| 10 | 20 | 30 | 40 |

你看到错误了吗？通过检查第 16 行计算平均值的语句，我们发现了一个错误。除法运算在加法运算之前执行，因此必须将该语句重写为

```
avg = (num1 + num2 + num3) / 3;
```

手动跟踪是一个简单的过程，它将你的注意力集中在程序的每条语句上。这通常可以帮助你定位不明显的错误。

## 3.12 绿色田野景观案例研究—第 1 部分

### 问题描述

Green Fields 景观公司提供的一项服务是销售和运送覆盖物，覆盖物按立方码计量和定价。你被要求创建一个程序，以确定客户需要的覆盖物立方码数量和总价格。

### 程序设计

### 程序步骤

程序必须执行以下一般步骤（此步骤列表有时称为一般伪代码）：

- 1. 设置一立方码覆盖物的价格（目前为 22.00）。
- 2. 要求用户输入需要覆盖的平方英尺数以及要铺设在这片区域上的覆盖物深度。
- 3. 计算所需的覆盖物立方英尺数。
- 4. 计算所需的覆盖物立方码数量。
- 5. 计算覆盖物的总价格。
- 6. 显示结果。

### 将输入值的变量

```
double squareFeet       // square feet of land to be covered
int   depth             // how many inches deep the mulch is to be spread
```

### 将输出值的变量

```
double cubicYards       // number of cubic yards of mulch needed
double totalPrice       // total price for all the cubic yards ordered
```

### 程序常量

```
double PRICE_PER_CUBIC_YD   // the price for 1 delivered cubic yard of mulch
```

### 其他变量

```
double cubicFeet        // number of cubic feet of mulch needed
```

### 详细伪代码（包括实际变量名和所需计算）

```
PRICE_PER_CUBIC_YD = 22.00
Input squareFeet        // with prompt
Input depth             // with prompt
cubicFeet = squareFeet * (depth / 12.0)
cubicYards = cubicFeet / 27
totalPrice = cubicYards * PRICE_PER_CUBIC_YD
Display cubicYards, PRICE_PER_CUBIC_YD, and totalPrice
```

### 程序

在检查伪代码的逻辑错误后，下一步是将伪代码扩展为最终程序。如程序 3-36 所示。

### 程序 3-36

```
// This program is used by Green Fields Landscaping to compute the
// number of cubic yards of mulch a customer needs and its price.
#include <iostream>
#include <cmath>
using namespace std;

const double PRICE_PER_CUBIC_YD = 22.00;

int main()
{
   double squareFeet; // square feet of land to be covered
   int depth; // inches deep the mulch is to be spread
   double cubicFeet, // number of cubic feet of mulch needed
          cubicYards, // number of cubic yards of mulch needed
          totalPrice; // total price for all the cubic yards ordered

   // Get inputs
   cout << "Number of square feet to be covered with mulch: ";
   cin >> squareFeet;
   cout << "Number of inches deep: ";
   cin >> depth;

   // Perform calculations
   cubicFeet = squareFeet * (depth / 12.0);
   cubicYards = cubicFeet / 27;
   totalPrice = cubicYards * PRICE_PER_CUBIC_YD;

   // Display outputs
   cout << "\nNumber of cubic yards needed: " << cubicYards << endl;
   cout << fixed << showpoint << setprecision(2);
   cout << "Price per cubic yard: $" << setw(7)
        << PRICE_PER_CUBIC_YD << endl;
   cout << "Total price: " << "$" << setw(7)
        << totalPrice << endl << endl;

   return 0;
}
```

### 程序输出（示例输入以粗体显示）

需要用覆盖物覆盖的平方英尺数：270[Enter]
深度（英寸）：12[Enter]

所需的立方码数量：10
每立方码价格：$ 22.00
总价格：$ 220.00

### 程序输出（不同示例输入以粗体显示）

需要用覆盖物覆盖的平方英尺数：800[Enter]
深度（英寸）：3[Enter]

所需的立方码数量：7.40741
每立方码价格：$ 22.00
总价格：$ 162.96

## 通用箱子公司案例研究

以下包含第 3 章介绍的材料应用的其他案例研究，可以在本书的配套网站上找到。

本案例研究开发了一个程序，该程序接受要建造的箱子的尺寸，并输出其体积、建造成本、销售成本和利润的信息。该案例研究说明了主要的程序开发步骤：初始问题描述、使用层次图和伪代码进行程序设计、开发创建输出所需的算法、最终可运行程序的源代码，以及使用多个测试用例运行程序生成的输出。

## 3.13 综合运用：单词游戏

凭借你迄今所学的编程知识，你可以开始构建简单的游戏。这里有一个创建单词游戏程序的示例。它将要求玩家输入以下内容：

- 他们的姓名（name）
- 城市名称（city）
- 一项有趣的活动（activity）
- 一种动物类型（animal）
- 一种可购买的食物或产品（product）
- 一个形容词名词（petname）
- 10 到 50 之间的数字（age）
- 0 到 15 之间的数字（kids）

然后它将使用这些词显示一个故事。

### 程序 3-37

```
// This program uses strings to play a word game.
#include <iostream>
#include <string>

using namespace std;

int main()
{
    // Stored strings
    string s1 = "There once was a person named ",
        s2 = " who lived in ",
        s3 = " who loved ",
        s4 = ". At the age of ",
        s5 = ", ",
        s6 = " graduated \nfrom high school and went to work in a ",
        s7 = " factory.\n",
        s8 = " got married and had ",
        s9 = " children and a pet ",
        s10 = " named ",
        s11 = ". \nEvery weekend the family and ",
        s12 = " had fun ",
        s13 = " together.";

    // Values input by the user
    string name, city, activity, animal, product, petName;
    int age, kids;

    cout << "Enter the following information and I'll ";
    cout << "tell you a story.\n\n";
    cout << "Your name: ";
    getline(cin, name);

    cout << "The name of a city: ";
    getline(cin, city);

    cout << "A physical activity (e.g. jogging, playing baseball): ";
    getline(cin, activity);

    cout << "An animal: ";
    getline(cin, animal);

    cout << "A food or product you can buy: ";
    getline(cin, product);

    cout << "An adjective noun (e.g. blue car): ";
    getline(cin, petName);

    cout << "A number between 10 and 50: ";
    cin >> age;

    cout << "A number between 0 and 15: ";
    cin >> kids;

    cout << endl << s1 << name << s2 << city << s3 << activity;
    cout << s4 << age << s5 << name << s6 << product << s7;
    cout << name << s8 << kids << s9 << animal << s10 << petName;
    cout << s11 << petName << s12 << activity << s13 << endl;

    return 0;
}

