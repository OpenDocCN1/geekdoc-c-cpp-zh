


```
void double_update(BankAccount& the_account);
//Precondition: the_account has previously been given a value
//(that is, its member variables have been given values).
//Postcondition: The account balance has been changed so that
// two years' interest has been posted to the account.
```

21. 为以下函数声明提供函数定义。
类 BankAccount 在显示 10.5 中定义。

```
BankAccount new_account(BankAccount old_account);
//Precondition: old_account has previously been given a value
//(that is, its member variables have been given values).
//Returns the value for a new account that has a balance of zero
//and the same interest rate as the old_account.
```

例如，定义此函数后，程序可以包含以下内容：

```
BankAccount account3, account4;
account3.set(999, 99, 5.5);
account4 = new_account(account3);
account4.output(cout);
```

这将产生以下输出：

![](img/c90b04008604404dac5baf37159858ca_607_0.png)

## 用于初始化的构造函数

在声明对象时，您通常希望初始化对象的一些或全部成员变量。正如我们在本书后面将看到的，您可能还想采取其他初始化操作，但初始化成员变量是最常见的初始化类型。C++ 包含用于此类初始化的特殊规定。定义类时，可以定义一种称为构造函数的特殊成员函数。构造函数是在声明该类的对象时自动调用的成员函数。构造函数用于初始化成员变量的值，并执行可能需要的任何其他类型的初始化。定义构造函数的方式与定义任何其他成员函数相同，但有两点例外：

- 1. 构造函数必须与类同名。例如，如果类名为 BankAccount，则该类的任何构造函数都必须命名为 BankAccount。

- 2. 构造函数定义不能返回值。此外，在函数声明开头或函数头中，不能给出任何返回类型，甚至包括 void。

例如，假设我们想为显示 10.5 中显示的 BankAccount 类型对象添加一个构造函数，用于初始化余额和利率。类定义可以如下（为了节省空间，我们省略了一些注释，但应包含它们。）

```
class BankAccount
{
public:
    BankAccount(int dollars, int cents, double rate);
    //Initializes the account balance to $dollars.cents and
    //initializes the interest rate to rate percent.
    void set(int dollars, int cents, double rate);
    void set(int dollars, double rate);
    void update();
    double get_balance();
    double get_rate();
    void output(ostream& outs);
private:
    double balance;
    double interest_rate;
    double fraction(double percent);
};
```

请注意，构造函数名为 BankAccount，即类名。还请注意，构造函数 BankAccount 的函数声明不以 void 或任何其他类型名开头。最后，请注意，构造函数位于类定义的 public 部分中。通常，您应将构造函数设为公共成员函数。如果将所有构造函数都设为私有成员，则无法声明该类类型的任何对象，这将使类完全无用。

使用重新定义的 BankAccount 类，可以按如下方式声明并初始化两个 BankAccount 类型的对象：

```
BankAccount account1(10, 50, 2.0), account2(500, 0, 4.5);
```

假设构造函数的定义执行了我们承诺的初始化操作，则上述声明将声明对象 account1，将 account1.balance 的值设为 10.50，并将 account1.interest_rate 的值设为 2.0。因此，对象 account1 被初始化为表示余额为 $10.50 且利率为 2.0% 的银行账户。同样，account2 被初始化为表示余额为 $500.00 且利率为 4.5% 的银行账户。实际情况是，声明对象 account1，然后用三个参数 10、50 和 2.0 调用构造函数 BankAccount。同样，声明 account2，然后用参数 500、0 和 4.5 调用构造函数 BankAccount。从概念上讲，结果等价于以下内容（尽管在 C++ 中不能这样写）：

```
BankAccount account1, account2; //PROBLEMS--BUT FIXABLE
account1.BankAccount(10, 50, 2.0); //VERY ILLEGAL
account2.BankAccount(500, 0, 4.5); //VERY ILLEGAL
```

如注释所示，您不能将这三行放入程序中。第一行可以改为可接受，但对构造函数 BankAccount 的两次调用是非法的。构造函数不能以与普通成员函数相同的方式调用。尽管如此，当我们编写这三行时，我们希望发生的事情是明确的，当您按如下方式声明对象 account1 和 account2 时，这会自动发生：

```
BankAccount account1(10, 50, 2.0), account2(500, 0, 4.5);
```

构造函数的定义与任何其他成员函数的定义方式相同。例如，如果您通过添加刚才描述的构造函数来修订 BankAccount 类的定义，则还需要添加以下构造函数定义：

```
BankAccount::BankAccount(int dollars, int cents, double rate)
{
    if ((dollars < 0) || (cents < 0) || (rate < 0))
    {
        cout << "Illegal values for money or interest rate.\n";
        exit(1);
    }

    balance = dollars + 0.01*cents;
    interest_rate = rate;
}
```

由于类和构造函数同名，函数头中出现了两次 BankAccount：作用域解析运算符 :: 之前的 BankAccount 是类名，之后的 BankAccount 是构造函数名。还请注意，构造函数定义的头中未指定返回类型，甚至不包括 void 类型。除这些点外，构造函数可以与普通成员函数以相同方式定义。

您可以重载构造函数名（如 BankAccount::BankAccount），就像可以重载任何其他成员函数名一样，例如我们在显示 10.5 中对 BankAccount::set 所做的。事实上，构造函数通常被重载，以便对象可以以多种方式初始化。例如，在显示 10.6 中，我们重新定义了 BankAccount 类，使其拥有三个版本的构造函数。这种重新定义重载了构造函数名 BankAccount，使其可以接受三个参数（如我们刚才讨论的）、两个参数或无参数。

例如，假设您在声明 BankAccount 类型对象时只提供两个参数，如下例所示：

```
BankAccount account1(100, 2.3);
```

然后，对象 account1 被初始化为表示余额为 $100.00 且利率为 2.3% 的账户。

另一方面，如果不提供任何参数，如下例所示，BankAccount account2；

则对象被初始化为表示余额为 $0.00 且利率为 0.0% 的账户。请注意，当构造函数没有参数时，对象声明中不应包含任何括号。以下是错误的：

```
BankAccount account2(); //WRONG! DO NOT DO THIS!
```

在某些情况下，一旦拥有良好的构造函数定义集，就可以省略 set 等修改器成员函数。您可以使用显示 10.6 中重载的构造函数 BankAccount 创建带有所选值的新 BankAccount 对象。但是，调用构造函数会创建新对象，因此如果要更改对象中现有的成员变量，则应使用修改器函数。

## 显示 10.6 带有构造函数的类（第 1 部分，共 3 部分）

```
1 //Program to demonstrate the class BankAccount.
2
3 #include <iostream>
4 using namespace std;
5
6 //Class for a bank account:
7 class BankAccount
8 {
9 public:
10 BankAccount(int dollars, int cents, double rate);
11 //Initializes the account balance to $dollars.cents and
12 //initializes the interest rate to rate percent.
13 BankAccount(int dollars, double rate);
14 //Initializes the account balance to $dollars.00 and
15 //initializes the interest rate to rate percent.
16 BankAccount( );
17 //Initializes the account balance to $0.00
18 //and the interest rate to 0.0%.
19 void set(int dollars, int cents, double rate);
20 //Postcondition: The account balance has been set to $dollars.cents;
21 //The interest rate has been set to rate percent.
22 void set(int dollars, double rate);
23 //Postcondition: The account balance has been set to $dollars.00.
24 //The interest rate has been set to rate percent.
25 void update( );
```


