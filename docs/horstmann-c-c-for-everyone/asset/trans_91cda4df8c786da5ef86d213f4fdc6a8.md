

Consider this sample program:

```cpp
int x;
int mystery(int x)
{
    int s = 0;
    for (int i = 0; i < x; i++)
    {
        int x = i + 1;
        s = s + x;
    }
    return x;
}
int main()
{
    x = 4;
    int s = mystery(x);
    cout << s << endl;
}
```

- 28. 哪一行定义了全局变量？
- 29. 哪几行定义了名为 x 的局部变量？
- 30. 哪几行位于第 2 行中 x 定义的作用域内？
- 31. 第 14 行的赋值语句改变了哪个变量？
- 32. 这个程序定义了两个同名变量，它们的作用域不重叠。它们是什么？

立即练习 现在你可以尝试本章末尾的练习：R5.8, R5.9。

## 避免使用全局变量

有些情况需要使用全局变量（例如 cin 和 cout），但这种情况非常罕见。使用全局变量的程序难以维护和扩展，因为你不再能将每个函数视为一个简单接收参数并返回结果的“黑盒”。当函数修改全局变量时，理解函数调用的效果会变得更加困难。随着程序规模增大，这种困难会迅速增加。与其使用全局变量，不如使用函数参数在程序的不同部分之间传递信息。

## 5.9 引用参数

如果你想编写一个修改参数值的函数，必须使用引用参数才能允许这种更改。我们首先解释为什么需要不同的参数类型，然后向你展示引用参数的语法。

考虑一个模拟从银行账户中取出指定金额的函数，前提是资金充足。如果资金不足，则扣除 10 美元的罚金。该函数的使用方式如下：

```cpp
double harrys_account = 1000;
withdraw(harrys_account, 100); // Now harrys_account is 900
withdraw(harrys_account, 1000); // Insufficient funds. Now harrys_account is 890
```

这是第一次尝试：

```cpp
void withdraw(double balance, double amount) // Does not work
{
    const double PENALTY = 10;
    if (balance >= amount)
        balance = balance - amount;
    else
        balance = balance - PENALTY;
}
```

但这行不通。

让我们逐步了解函数调用 withdraw(harrys_account, 100)——参见图 6。当函数开始时，参数变量 balance 被创建 ① 并设置为与 harrys_account 相同的值，amount 被设置为 100 ②。然后 balance 被修改 ③。当然，这种修改对 harrys_account 没有影响，因为 balance 是一个独立的变量。当函数返回时，balance 被遗忘，没有从 harrys_account 中取出任何资金 ④。

![](img/a735f9b626e35f219906b2e4385b73b7_248_0.png)

图 6 当 balance 和 account 为值参数时

![](img/a735f9b626e35f219906b2e4385b73b7_249_0.png)

图 7 引用参数和值参数

> 修改值参数对调用者没有影响。

参数变量 balance 被称为**值参数**，因为它是用所提供参数的值来初始化的。我们迄今编写的所有函数都使用值参数。然而，在这种情况下，我们不仅希望 balance 与 harrys_account 具有相同的值。我们希望 balance 引用实际变量 harrys_account（或 joes_account 或调用中提供的任何变量）。该变量的内容应被更新。

当你想要更新函数调用中提供的变量时，使用引用参数。当我们将 balance 变为引用参数时，balance 不是一个新变量，而是对现有变量的引用。对 balance 的任何更改实际上都是对 balance 在该特定调用中引用的变量的更改。图 7 展示了值参数和引用参数之间的区别。

> 引用参数引用函数调用中提供的变量。

```cpp
void withdraw(double& balance, double amount)
```

要指示引用参数，请在类型名称后放置 &。

类型 double& 读作“double 的引用”，或者更简短地说，“double 引用”。

withdraw 函数现在有两个参数变量：一个是“double 引用”类型，另一个是 double 类型的值参数。函数体保持不变。改变的是对 balance 变量赋值的含义。赋值语句

```cpp
balance = balance - amount;
```

现在会更改传递给函数的变量（参见图 8）。

![](img/a735f9b626e35f219906b2e4385b73b7_249_1.png)

银行余额的引用参数就像一张 ATM 卡——它允许你更改余额。相比之下，值参数只能告诉你余额。

![](img/a735f9b626e35f219906b2e4385b73b7_250_0.png)

图 8 当 balance 为引用参数时

例如，调用

```cpp
withdraw(harrys_account, 100);
```

修改变量 harrys_account，而调用

```cpp
withdraw(sallys_account, 150);
```

修改变量 sallys_account。

> 修改引用参数会更新调用中提供的变量。

引用参数的实参必须始终是一个变量。提供一个数字会是错误的：

```cpp
withdraw(1000, 500); // Error: argument for reference parameter must be a variable
```

原因很明显——函数修改引用参数，但不可能更改数字的值。出于同样的原因，你不能提供一个表达式：

```cpp
withdraw(harrys_account + 150, 500);
// Error: argument for reference parameter must be a variable
```

## ch05/account.cpp

```cpp
#include <iostream>

using namespace std;

/**
* Withdraws the amount from the given balance, or withdraws
* a penalty if the balance is insufficient.
* @param balance the balance from which to make the withdrawal
* @param amount the amount to withdraw
*/
void withdraw(double& balance, double amount)
{
   const double PENALTY = 10;
   if (balance >= amount)
      balance = balance - amount;
   else
   {
      balance = balance - PENALTY;
   }
}

int main()
{
   double harrys_account = 1000;
   double sallys_account = 500;
   withdraw(harrys_account, 100);
   // Now harrys_account is 900
   withdraw(harrys_account, 1000); // Insufficient funds
   // Now harrys_account is 890
   withdraw(sallys_account, 150);
   cout << "Harry's account: " << harrys_account << endl;
   cout << "Sally's account: " << sallys_account << endl;
   return 0;
}
```

## 程序运行

Harry's account: 890
Sally's account: 350

![](img/a735f9b626e35f219906b2e4385b73b7_251_0.png)

33. 如果 amount 参数定义为 double& 而不是 double，withdraw 函数还能正确工作吗？

34. 下面的函数旨在将给定金额从一个账户转移到另一个账户。提供函数参数。

```cpp
void transfer(...)
{
   if (balance1 >= amount)
   {
      balance1 = balance1 - amount;
      balance2 = balance2 + amount;
   }
}
```

35. 修改 withdraw 函数，使其返回一个 bool 值，指示取款是否成功。如果余额不足，不要收取罚金。

36. 编写一个函数 minmax，使得调用 minmax(x, y, a, b) 将 a 设置为 x 和 y 中较小的值，将 b 设置为 x 和 y 中较大的值。

37. 这个程序打印什么？

```cpp
void mystery(int& a, int& b)
{
    a = a - b;
    b = b + a;
    a = b - a;
}
int main()
{
    int x = 4;
    int y = 3;
    mystery(x, y);
    cout << x << " " << y << endl;
}
```

立即练习 现在你可以尝试本章末尾的练习：R5.17, P5.14。

## 优先使用返回值而非引用参数

有些程序员使用引用参数作为设置函数结果的机制。例如，

```cpp
void cube_volume(double side_length, double& volume)
{
    volume = side_length * side_length * side_length;
}
```

然而，这个函数不如我们之前的 cube_volume 函数方便。它不能用于 cout << cube_volume(2) 这样的表达式中。只有当函数需要更新变量时才使用引用参数。

## 常量引用

将大对象（例如字符串值）作为值参数效率不高。将对象复制到参数变量中不如使用引用参数高效。使用引用参数时，只需将变量的位置而非其值传递给函数。

你可以通过使用常量引用（如下所示）来指示编译器，既获得引用参数的效率，又获得值参数的含义。该函数

```cpp
void shout(const string& str)
{
    cout << str << "!!!" << endl;
}
```

的工作方式与以下函数完全相同

```cpp
void shout(string str)
{
    cout << str << "!!!" << endl;
}
```

只有一个区别：对第一个函数的调用执行速度稍快一些。

