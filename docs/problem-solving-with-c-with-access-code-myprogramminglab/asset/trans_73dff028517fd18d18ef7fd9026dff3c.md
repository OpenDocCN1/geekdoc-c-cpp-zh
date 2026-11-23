
search(a, mid + 1, last, key, found, location);
它是这样做的。所以如果递归调用是正确的，那么整个操作就是正确的。
因此，在两种情况下，该函数都执行正确的操作（假设
递归调用执行正确的操作）。

函数 search 通过了我们的所有三个测试，因此它是一个良好的递归
函数定义。

## 效率

二分查找算法与简单按顺序尝试所有数组元素的算法相比，速度极快。
在二分查找中，你一开始就排除大约一半的数组。接着你排除四分之一，
再排除八分之一，以此类推。这些节省累积起来，形成了一个速度极快的
算法。对于包含 100 个元素的数组，二分查找最多只需将 7 个数组元素
与键进行比较。简单的串行查找最多可能将 100 个数组元素与键进行比较，
平均而言大约比较 50 个数组元素。而且，数组越大，节省的效果就越显著。
对于包含 1000 个元素的数组，二分查找只需将大约 10 个数组元素与键值
进行比较，而简单的串行查找算法平均需要比较 500 个。

函数 search 的迭代版本在显示 14.8 中给出。在某些系统上，迭代版本
的运行效率会高于递归版本。迭代版本的算法是通过镜像递归版本推导出来的。
在迭代版本中，局部变量 first 和 last 承担了递归版本中参数的角色，
这些参数也名为 first 和 last。正如本例所示，即使你预期稍后将其转换为
迭代算法，推导递归算法通常也是有意义的。

### 迭代版本

## 显示 14.8 二分查找的迭代版本

### 函数声明

```
void search(const int a[], int low_end, int high_end,
    int key, bool& found, int& location);
//Precondition: a[low_end] through a[high_end] are sorted in increasing
//order.
//Postcondition: If key is not one of the values a[low_end] through
//a[high_end], then found == false; otherwise, a[location] == key and
//found == true.
```

### 函数定义

```
void search(const int a[], int low_end, int high_end,
    int key, bool& found, int& location)
{
    int first = low_end;
    int last = high_end;
    int mid;
    found = false; //so far
    while ( (first <= last) && !(found) )
    {
       mid = (first + last)/2;
       if (key == a[mid])
       {
          found = true;
          location = mid;
       }
       else if (key < a[mid])
       {
          last = mid - 1;
       }
       else if (key > a[mid])
       {
          first = mid + 1;
       }
    }
}
```

## 编程示例 递归成员函数

类的成员函数可以是递归的。成员函数可以像普通函数一样使用递归。显示 14.9 包含一个递归成员函数的示例。该显示中使用的类 BankAccount 与在显示 10.6 中定义的名为 BankAccount 的类相同，只是我们重载了成员函数名 update。update 的第一个版本没有参数，并将一年的单利记入银行账户余额。另一个（新）版本的 update 接受一个 int 参数，表示若干年。该成员函数通过记入该年数的利息来更新账户。update 的新版本是递归的；具有一个名为 years 的参数；并使用以下算法：

- 如果年数为 1，则 //停止情况：调用另一个名为 update 的函数（即不带参数的那个）。
- 如果年数大于 1，则 //递归情况：进行递归调用以记入 years-1 年的利息，然后调用另一个名为 update 的函数（即不带参数的那个）以再记入一年的利息。

## 显示 14.9 递归成员函数

```
//Program to demonstrate the recursive member function update(years).
#include <iostream>
using namespace std;
//The class BankAccount in this program is an
//Class for a bank account: improved version of the class BankAccount
class BankAccount given in Display 10.6.
{
public:
BankAccount(int dollars, int cents, double rate);
//Initializes the account balance to $dollars.cents and
//Initializes the interest rate to rate percent.
BankAccount(int dollars, double rate);
//Initializes the account balance to $dollars.00 and
//Initializes the interest rate to rate percent.
BankAccount( );
//Initializes the account balance to $0.00 and
//Initializes the interest rate to 0.0%.
void update( );
//Postcondition:
//has been added to the account balance.
void update(int years);
//account balance. Interest is compounded annually.
double get_balance( );
//Returns the current account balance.
double get_rate( );
//Returns the current account interest rate as a percentage.
void output(ostream& outs);
//Precondition: If outs is a file output stream, then outs has already
//been connected to a file.
//Postcondition: Balance & interest rate have been written to the stream outs.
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
cout.setf(ios::showpoint);
cout.precision(2);
cout << "If you deposit $100.00 at 5% interest, then\n"
     << " in ten years your account will be worth $"
     << your_account.get_balance( ) << endl;
return 0;
}
void BankAccount::update( )
{
    balance = balance + fraction(interest_rate)*balance;
}
void BankAccount::update(int years)
{
    if (years == 1)
        update( );
    else if (years > 1)
    {
        update(years - 1);
        update( );
    }
}
```

<其他成员函数的定义在显示 10.5 和显示 10.6 中给出，但你无需阅读这些定义即可理解本示例。>

## 示例对话

如果你以 5% 的利率存入 100.00 美元，那么
十年后你的账户将价值 162.89 美元

可以通过检查名为“递归设计技术”的小节中给出的三点，轻松看出该算法能产生所需结果。

- 1. 没有无限递归：每次递归调用将年数减 1，直到年数最终变为 1，即停止情况。因此没有无限递归。

- 2. 每个停止情况都为该情况执行正确的操作：唯一的停止情况是 years==1。这种情况产生正确的操作，因为它只是调用另一个名为 update 的重载成员函数，我们在第 10 章中检查过该函数的正确性。

- 3. 对于涉及递归的情况，如果所有递归调用都正确执行，那么整个情况就正确执行：递归情况（即 years>1）工作正确，因为如果递归调用正确记入了 years-1 年的利息，那么只需再记入一年的利息，而对重载的无参数版本 update 的调用将正确记入一年的利息。因此，如果递归调用执行正确的操作，那么 years>1 情况的整个操作也将正确。

在本示例中，我们重载了 update，因此有两个名为 update 的不同函数：一个不带参数，另一个带单个参数。不要混淆对这两个名为 update 的函数的调用。就编译器而言，这两个不同的函数只是碰巧同名。当带一个参数的函数 update 的定义中包含对不带参数的 update 版本的调用时，那不是递归调用。只有对具有完全相同函数声明的 update 版本的调用才是递归调用。要了解这里涉及的内容，请注意，我们本可以将不带参数的 update 版本命名为 post_one_year()，而不是将其命名为 update()，那么递归版本的 update 定义将如下所示：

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

不要混淆递归和重载。当你重载函数名时，你是在给两个不同的函数相同的名称。如果这两个函数中的一个定义包含对另一个的调用，那不是递归。在递归函数定义中，函数的定义包含对具有完全相同定义的完全相同函数的调用，而不是对碰巧使用相同名称的某个其他函数的调用。如果你混淆重载和递归，那也不是太严重的错误，因为两者都是合法的。这只是一个术语问题，以便你能与其他程序员清晰地沟通，并理解底层过程。
