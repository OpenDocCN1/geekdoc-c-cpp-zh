

在定义时将 x 初始化为 0 的单条语句。

```cpp
int x = 0;
```

- 17. 以下代码合法吗？为什么或为什么不？

```cpp
const int LIMIT = 100;
int array[LIMIT] = {0};
```

- 18. 编写一条 cout 语句，使变量 division 在八个字符宽的字段中以定点表示法显示，带小数点和两位小数。

- 19. 编写一条 cout 语句，使变量 profit 在 12 个字符宽的字段中以定点表示法显示，带小数点和四位小数。

- 20. 必须包含哪个头文件
  - A) 执行像 sqrt 这样的数学函数？
  - B) 使用文件？
  - C) 使用像 setprecision 这样的流操纵符？

## 算法工作台

- 21. 一家保龄球馆为三局比赛平均分最低的保龄球手提供奖品。编写一个程序的伪代码算法，该程序输入三个保龄球得分，计算并显示它们的平均值。

- 22. Pet World 为老年人提供 15% 的折扣。编写一个程序的伪代码算法，该程序输入销售金额，然后计算并显示客户节省的金额和必须支付的金额。

- 23. 一家零售店授予其客户最大信用额度。每位客户的可用信用额度为其最大信用额度减去已使用的信用额度。编写一个程序的伪代码算法，该程序询问客户的最大信用额度和已使用的信用额度，然后计算并显示客户的可用信用额度。

- 24. Little Italy 披萨店对 12 英寸直径的香肠披萨收费 12.00 美元，对 14 英寸直径的香肠披萨收费 14.00 美元。编写伪代码算法，计算并显示每种披萨每平方英寸给店铺带来多少收入。（提示：你需要先计算每个披萨有多少平方英寸。）

## 预测输出

- 25. 跟踪以下程序并说明每个程序将显示什么。（有些需要计算器。）

  A) （假设用户输入 38711。使用计算器。）

```cpp
#include <iostream>
using namespace std;

int main()
{
    double salary, monthly;
    cout << "What is your annual salary? ";
    cin >> salary;
    monthly = static_cast<double>(salary) / 12;
    cout << "Your monthly wage is " << monthly << endl;
    return 0;
}
```

  B)

```cpp
#include <iostream>
using namespace std;
int main() {
    long x, y, z;
    x = 2; y = 4;
    z = x + y;
    cout << z;
    return 0;
    cout << x << " + " << y << " = " << z << endl;
}
```

  C)

```cpp
#include <iostream>
using namespace std;
#define MAX "100000"
#define MIN "1"
#define MSG "The sum is: "
int main() {
    cout << MAX << " " << MIN;
    cout << "In " << MSG << " " << MAX << " + " << MIN << " = " << MAX + MIN << endl;
    return 0;
}
```

- 26. A) （假设用户输入 George Washington。）

```cpp
#include <iostream>
#include <string>
using namespace std;
int main() {
    string firstName;
    cout << "What is your name? ";
    cin >> firstName;
    cout << "Hello, " << firstName << endl;
    return 0;
}
```

  B) （假设用户输入 George Washington。）

```cpp
#include <iostream>
#include <string>
using namespace std;
int main() {
    string overloaded;
    cout << "What is your name? ";
    getline(cin, overloaded);
    cout << "Hello " << overloaded << endl;
    return 0;
}
```

  C) （假设用户输入 36720152。使用计算器。）

```cpp
#include <iostream>
using namespace std;
int main()
{
    long seconds;
    double minutes, hours, days, weeks, years;
    cout << "Enter the number of seconds that you've elapsed since one time in the past until now: ";
    cin >> seconds;
    cout << "It's " << seconds << " seconds.";
    minutes = seconds / 60;
    hours = minutes / 60;
    days = hours / 24;
    weeks = days / 7;
    years = days / 365;
    cout << "That's " << minutes << " minutes, " << hours << " hours, " << days << " days, " << weeks << " weeks, " << years << " years.";
    return 0;
}
```

## 查找错误

- 27. 以下每个程序都有一些错误。尽可能找出多个错误。

  A)

```cpp
using namespace std;
int main()
{
    double number1, number2, sum;

    cout << "Enter a number: ";
    cin >> number1;
    cout << "Enter another number: ";
    cin >> number2;

    sum = number1 + number2;

    cout << "The sum of the two numbers is " << sum
    << endl;

    return 0;
}
```

  B)

```cpp
#include <iostream>
using namespace std;

int main()
{
    int number1, number2;

    double quotient;

    cout << "Enter two numbers and I will
    divide them." << endl;
    cout << "The first by the second for you." << endl;
    cin >> number1; number2;
    cout << "number1: ";
    cin >> number1;
    cout << "number2: ";
    cin >> number2;
    quotient = static_cast<double>(number1)/number2;
    cout << quotient;
}
```

- 28. A)

```cpp
using namespace std;

int main()
{
    int number1, number2, product;

    cout << "Enter two numbers and I will
    multiply them." << endl;
    cout << "The first by the second for you." << endl;
    cin >> number1 >> number2;
    number1 = 50;
    number2 = 50;
    product = number1 * number2;
    cout << "The product of number1 * number2 is " << product << endl;
    return 0;
}
```

- 28. B)

```cpp
#include <iostream>
using namespace std;

int main()
{
    int number1, number2;

    cout << "Enter two numbers and I will
    multiply them." << endl;
    cout << "The first by the second for you." << endl;
    cin >> number1 >> number2;
    number1 = 50;
    number2 = 50;
    product = number1 * number2;
    cout << "The product of number1 * number2 is " << product << endl;
    return 0;
}
```

- 29. A)

```
Pseudocode:
using namespace std;
main
{
    double number; int half;
    cout << "Enter a number and I will divide
    cin >> number;
    half = int(number / 2);
    cout << "half is ";
    cout << half << endl;
}
```

- 29. B)

```
Pseudocode:
Input (name);
Output ("Hello ");
Output (name);
repeat
    Output ("Enter your name ");
    Input (name);
until name = "END"
Output ("Press the ENTER key to end this program ");
    Input (END)
return 0;
}
```

## 软技能

程序员通常与其他程序员组成团队来开发软件。团队成员之间能够清晰沟通非常重要。

- 30. 假设你和一位同学被指派共同开发问题 24 中描述的披萨成本程序。你已经为该程序开发了伪代码算法并交给了你的搭档。你的搭档为该程序开发了流程图。写一段你可能会发回的电子邮件，清楚地解释算法如何工作、必须完成哪些步骤、为什么必须按特定顺序完成，以及你在伪代码算法中指定的计算为什么正确。使用拼写和语法正确的完整英文句子写出你的答案。

## 编程挑战

### 1. 每加仑英里数

编写一个计算汽油里程的程序。程序应提示用户输入汽车油箱能容纳的加仑数以及加满油能行驶的英里数。然后计算并显示汽车每加仑能行驶多少英里。

### 2. 体育场座位

体育场有三个座位类别。对于垒球比赛，A 类座位票价 15 美元，B 类座位票价 12 美元，C 类座位票价 9 美元。编写一个程序，询问每类座位售出了多少张票，然后显示门票销售产生的收入金额。以两位小数的定点表示法格式化美元金额，并确保始终显示小数点。

![](img/c9f24889fd2f47832bbfd58a740f2229_287_0.png)

解决体育场座位问题

### 3. 住房成本

编写一个程序，提示用户输入以下每项与住房相关的支出的月成本：

- 房租或按揭付款
- 公用事业费
- 电话费
- 有线电视费

然后程序应显示这些支出的总月成本和总年成本。

