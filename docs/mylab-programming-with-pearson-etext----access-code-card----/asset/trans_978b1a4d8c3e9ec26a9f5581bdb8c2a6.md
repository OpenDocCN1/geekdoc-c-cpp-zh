


- b) 使用cin和>>输入无符号整型变量y。
- c) 声明无符号整型变量i并将其初始化为1。
- d) 声明无符号整型变量power并将其初始化为1。
- e) 将变量power乘以x并将结果赋给power。
- f) 将变量i预自增1。
- g) 确定i是否小于或等于y。
- h) 使用cout和<<输出整型变量power。

### 4.8 编写一个C++程序，使用练习4.7中的语句计算x的y次幂。程序应包含一个while循环语句。

### 4.9 找出并纠正以下各项中的错误：

- a) while ( c <= 5 )
  {
  product *= c;
  ++c;
  }
- b) cin >> value;
- c) if ( gender == 1 )
  cout << "Mean" << endl;
  else
  cout << "Mean" << endl;

### 4.10 以下while循环语句有什么问题？

```
while ( z >= 0 )
sum += z;
```

## 自测练习答案

4.1 a) 顺序、选择和重复。b) if...else。c) 计数器控制或确定的。d) 哨兵、信号、标志或哑值。

```
4.2
x = x + 1;
x += 1;
++x;
x++;
```

4.3 a) z = x++ + y;
b) if ( count > 10 )
   cout << "Count is greater than 10" << endl;
c) total = --x;
d) q %= divisor;
   q = q % divisor;

4.4 a) unsigned int sum = 0;
b) unsigned int x = 1;
c) sum = x;
   or
   sum += x;
d) cout << "The sum is: " << sum << endl;

4.5 请参见以下代码：

```
// Exercise 4.5 Solution: ex04_05.cpp
// Calculate the sum of the integers from 1 to 10.
#include <iostream>
using namespace std;
int main()
{
   unsigned int sum = 0; // stores sum of integers 1 to 10
   unsigned int x = 1; // counter

   while ( x <= 10 ) // loop 10 times
   {
      sum += x; // add x to sum
      ++x; // increment x
   } // end while

   cout << "The sum is: " << sum << endl;
}
```

总和为：55

4.6 a) product = 25, x = 6;
b) quotient = 0, x = 6;

4.7 a) cin >> x;
b) cin >> y;
c) unsigned int i = 1;
d) unsigned int power = 1;
e) power = x;
   or
   power = power * x;
   ++i;
f) if ( i < y )
g) cout << power << endl;

4.8 请参见以下代码：

```
// Exercise 4.8 Solution: ex04_08.cpp
// Raise x to the y power.
#include <iostream>
using namespace std;

int main()
{
   unsigned int i = 1; // initialize i to begin counting from 1
   unsigned int power = 1; // initialize power

   cout << "Enter base as an integer: "; // prompt for base
   unsigned int x; // base
   cin >> x; // input base

   cout << "Enter exponent as an integer: "; // prompt for exponent
   cin >> y; // input exponent

   // count from 1 to y and multiply power by x each time
   while ( i <= y )
   {
      power *= x;
      ++i;
   } // end while
   cout << power << endl; // display result
} // end main
```

Enter base as an integer: 2
Enter exponent as an integer: 3
8

### 4.9

- a) 错误：缺少while循环体的右闭合花括号。
  纠正：在语句c++之后添加右闭合花括号。
- b) 错误：使用了流插入而不是流提取。
  纠正：将<<更改为>>。
- c) 错误：else后面的分号是逻辑错误。第二个输出语句总是执行。
  纠正：删除else后面的分号。

在while语句中，变量z的值从未改变。因此，如果循环继续条件（z >= 0）初始为真，将创建一个无限循环。为防止无限循环，必须递减z，使其最终小于0。

## 练习

### （纠正代码错误）找出并纠正以下各项中的错误：

- a) if ( age >= 65 );
  cout << "Age is greater than or equal to 65" << endl;
  else
  cout << "Age is less than 65" << endl;
- b) if ( age >= 65 )
  cout << "Age is greater than or equal to 65" << endl;
  else;
  cout << "Age is less than 65" << endl;
- c) unsigned int x = 1;
   unsigned int total;
   while ( x <= 10 )
   {
   total += x;
   ++x;
   }
- d) while ( x <= 100 )
   total += x;
   ++x;
- e) while ( y > 0 )
   cout << y << endl;
   ++y;

### （这个程序做什么？）以下程序打印什么？

```
// Exercise 4.12: ex04_12.cpp
// What does this program print?
#include <iostream>
using namespace std;
   
int main()
{
   unsigned int y = 0; // declare and initialize y
   unsigned int x = 1; // declare and initialize x
   unsigned int total = 0; // declare and initialize total

   while ( x < 10 ) // loop 10 times
   {
       y = x * x; // perform calculation
       cout << y << endl; // output result
       total += y; // add y to total
       ++x; // increment counter x
   } // end while

   cout << "Total is " << total << endl; // display result
} // end main
```

对于练习4.13–4.16，执行以下每个步骤：

- a) 阅读问题描述。
- b) 使用伪代码和自顶向下、逐步求精的方法制定算法。
- c) 编写C++程序。
- d) 测试、调试并执行C++程序。

### 4.13（油耗）驾驶员关心其汽车获得的里程。一位驾驶员通过记录每次行程的行驶英里数和使用的加仑数，跟踪了多次行程。开发一个C++程序，使用while语句输入每次行程的行驶英里数和使用的加仑数。程序应计算并显示每次行程获得的每加仑英里数，并打印到目前为止所有油箱的综合每加仑英里数。

```
Enter miles driven (-1 to quit): 287
Enter gallons used: 13
MPG this trip: 22.076923
Total MPG: 22.076923

Enter miles driven (-1 to quit): 200
Enter gallons used: 10
MPG this trip: 20.000000
Total MPG: 21.173913

Enter miles driven (-1 to quit): 120
Enter gallons used: 5
MPG this trip: 24.000000
Total MPG: 21.087971

Enter miles driven (-1 to quit): -1
```

### 4.14（信用额度）开发一个C++程序，用于确定商场客户是否超过了赊账账户的信用额度。对于每位客户，可获得以下信息：

- a) 账户号码（整数）
- b) 月初余额
- c) 本月该客户所有消费项目的总额
- d) 本月应用于该客户账户的所有贷项总额
- e) 允许的信用额度

程序应使用while语句输入这些信息中的每一项，计算新余额（= 月初余额 + 消费 - 贷项），并确定新余额是否超过客户的信用额度。对于信用额度被超标的客户，程序应显示客户的账户号码、信用额度、新余额以及消息“Credit Limit Exceeded。”

```
Enter account number (or -1 to quit): 100
Enter beginning balance: 5394.78
Enter total charges: 1000.00
Enter total credits: 500.00
Enter credit limit: 5500.00
New balance is 5894.78
Account: 100
Credit limit: 5500.00
Balance: 5894.78
Credit Limit Exceeded.
Enter Account Number (or -1 to quit): 200
Enter beginning balance: 1000.00
Enter total charges: 500.00
Enter total credits: 321.45
Enter credit limit: 321.00
New balance is 802.45
Enter Account Number (or -1 to quit): -1
```

### 4.15（销售佣金计算器）一家大公司按佣金制支付其销售人员的薪酬。销售人员每周获得200美元，外加当周总销售额的9%。例如，一位销售人员一周销售价值5000美元的化学品，将获得200美元外加5000美元的9%，即总共650美元。开发一个C++程序，使用while语句一次输入一名销售人员的总销售额，并计算和显示该销售人员的收入。一次处理一名销售人员的数据。

```
Enter sales in dollars (-1 to end): 5000.00
Salary is: $650.00
Enter sales in dollars (-1 to end): 6000.00
Salary is: $740.00
Enter sales in dollars (-1 to end): 7000.00
Salary is: $830.00
Enter sales in dollars (-1 to end): -1
```

### 4.16（薪资计算器）开发一个C++程序，使用while语句确定多名员工的总薪资。公司为每位员工前40个工作小时支付“标准工时”工资，为超过40小时的所有工作时间支付“1.5倍工资”。给定公司员工名单、每位员工上周工作的小时数以及每位员工的时薪。您的程序应为每位员工输入这些信息，并确定和显示员工的总薪资。

```
Enter hours worked (-1 to end): 39
Enter hourly rate of the employee (00.00): 10.00
Salary is $390.00
Enter hours worked (-1 to end): 40
Enter hourly rate of the employee (00.00): 10.00
Salary is $400.00
Enter hours worked (-1 to end): 41
Enter hourly rate of the employee (00.00): 10.00
Salary is $415.00
Enter hours worked (-1 to end): -1
```


