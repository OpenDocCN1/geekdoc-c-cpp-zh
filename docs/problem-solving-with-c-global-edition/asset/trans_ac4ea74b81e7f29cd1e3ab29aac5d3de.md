

## DISPLAY 14.9 递归成员函数（第 1 部分，共 2 部分）

```
//Program to demonstrate the recursive member function update(years).
#include <iostream>
using namespace std;      The class BankAccount in this program is an
//Class for a bank account:
class BankAccount
{
public:
    BankAccount(int dollars, int cents, double rate);
    //Initializes the account balance to $dollars.cents and
    //initializes the interest rate to rate percent.
    BankAccount(int dollars, double rate);
    //Initializes the account balance to $dollars.00 and
    //initializes the interest rate to rate percent.
    BankAccount( );
    //Initializes the account balance to $0.00 and
    //initializes the interest rate to 0.0%.
    void update( );      Two different functions
    //Postcondition: One year of simple interest with the same name
    //has been added to the account balance.
    void update(int years);
    //Postcondition: Interest for the number of years given has been added to the
    //account balance. Interest is compounded annually.
    double get_balance( );
    //Returns the current account balance.
    double get_rate( );
    //Returns the current account interest rate as a percentage.
    void output(ostream& outs);
    //Precondition: If outs is a file output stream, then outs has already
    //been connected to a file.
    //Postcondition: Balance and interest rate have been written to the stream outs.
private:
    double balance;
    double interest_rate;
    double fraction(double percent); //Converts a percentage to a fraction.
};
int main( )
{
    BankAccount your_account(100, 5);
    your_account.update(10);
    cout.setf(ios::fixed);
```

## DISPLAY 14.9 递归成员函数（第 2 部分，共 2 部分）

```
42      cout.setf(ios::showpoint);
43      cout.precision(2);
44      cout << "If you deposit $100.00 at 5% interest, then\n"
45           << "in ten years your account will be worth $"
46           << your_account.get_balance( ) << endl;
47      return 0;
48  }
49  
50  void BankAccount::update( )
51  {
52      balance = balance + fraction(interest_rate)*balance;
53  }
54  
55  void BankAccount::update(int years)
56  {
57      if (years == 1)
58      {
59          update( );
60      }
61      else if (years > 1)
62      {
63          update(years - 1); 
64          update( );
65      }
66  }
```

<其他成员函数的定义在 Display 10.5 和 Display 10.6 中给出，但无需阅读这些定义即可理解本示例。>

## 示例对话

如果你以 5% 的利率存入 100.00 美元，那么
十年后你的账户价值将为 162.89 美元

- 1. 不存在无限递归：每次递归调用都将年数减 1，直到年数最终变为 1，即停止情况。因此不存在无限递归。
- 2. 每个停止情况都为该情况执行正确的操作：唯一的停止情况是 years==1。这种情况产生正确的操作，因为它只是调用另一个名为 update 的重载成员函数，我们在第 10 章中检查了该函数的正确性。
- 3. 对于涉及递归的情况，如果所有递归调用都正确执行，那么整个情况就正确执行：递归情况（即 years>1）工作正确，因为如果递归调用正确记账了一年的利息，那么所需的只是再记账一年的利息，而对重载的无参数版本 update 的调用将正确记账一年的利息。因此，如果递归调用执行了正确的操作，那么 years>1 情况的整个操作也将正确。

## 重载

在本示例中，我们重载了 update，使得有两个名为 update 的不同函数：一个不接受参数，另一个接受单个参数。不要混淆对这两个名为 update 的函数的调用。就编译器而言，这两个函数只是碰巧同名。当带一个参数的函数 update 的定义包含对不接受参数的 update 版本的调用时，那不是递归调用。只有对具有完全相同函数声明的 update 版本的调用才是递归调用。要了解这里涉及的内容，请注意，我们本可以将不接受参数的 update 版本命名为 post_one_year()，而不是将其命名为 update()，那么递归版本的 update 的定义将如下所示：

```
void BankAccount::update(int years)
{
    if (years == 1)
    {
        post_one_year();
    }
    else if (years > 1)
    {
        update(years - 1);
        post_one_year();
    }
}
```

## 递归与重载

不要混淆递归和重载。当你重载函数名时，你是在给两个不同的函数相同的名称。如果这两个函数中的一个的定义包含对另一个的调用，那不是递归。在递归函数定义中，函数的定义包含对具有完全相同定义的完全相同函数的调用，而不是对碰巧使用相同名称的某个其他函数的调用。如果你混淆重载和递归，那不是太严重的错误，因为两者都是合法的。这只是一个术语准确的问题，以便你能与其他程序员清晰沟通并理解底层过程。

## 自测练习

15. 为以下函数编写递归函数定义：

```cpp
int squares(int n);
//Precondition: n >= 1
//Returns the sum of the squares of numbers 1 through n.

For example, squares(3) returns 14 because 1^2 + 2^2 + 3^2 is 14.
```

16. 编写 Display 14.9 中描述的单参数成员函数 BankAccount::update(int years) 的迭代版本。

## 章节摘要

- 如果一个问题可以归约为同一问题的更小实例，那么递归解法很可能容易找到和实现。
- 函数定义的递归算法通常包含两种情况：一种或多种包含至少一次递归调用的情况，以及一种或多种无需任何递归调用即可解决问题的停止情况。
- 编写递归函数定义时，始终确认函数不会产生无限递归。
- 定义递归函数时，使用子部分“递归设计技术”中给出的三个标准来确认函数的正确性。
- 当你设计递归函数来解决任务时，通常需要解决比给定任务更一般的问题。这可能是为了允许适当的递归调用，因为较小的问题可能不完全与给定任务相同。例如，在二分查找问题中，任务是搜索整个数组，但递归解法是搜索数组任何部分（全部或部分）的算法。

## 自测练习答案

1. 万岁

void stars(int n)
{
    cout << '* ';
    if (n > 1)
        stars(n - 1);
}

以下也是正确的，但更复杂：

void stars(int n)
{
    if (n <= 1)
    {
        cout << '*';
    }
    else
    {
        stars(n - 1);
        cout << '*';
    }
}

3. void backward(int n)
{
    if (n < 10)
    {
        cout << n;
    }
    else
    {
        cout << (n % 10); //write last digit
        backward(n / 10); //write the other digits backward
    }
}

4. 和 5. 第 4 题的答案是 write_up(int n)；第 5 题的答案是 write_down(int n)。

```cpp
#include <iostream>
using namespace std;
void write_down(int n)
{
    if (n > 1)
    {
        cout << n << " ";
        write_down(n - 1);
    }
}

void write_up(int n)
{
    if (n >= 1)
    {
        write_up(n - 1);
        cout << n << " ";
    }
}
```

