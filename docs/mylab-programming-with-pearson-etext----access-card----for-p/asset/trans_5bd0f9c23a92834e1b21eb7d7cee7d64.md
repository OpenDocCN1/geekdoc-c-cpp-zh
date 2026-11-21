

classes。继承的细节留到第 15 章介绍。你可能需要一段时间才能完全适应派生类的概念，但你很容易就能学到足够多的派生类知识，开始以一些简单且非常有用的方式使用它们。

## 派生类

考虑显示 10.7 中定义的 BankAccount 类。该类跟踪银行账户的金额和利率——这些是适用于任何计息账户的相当通用的功能。如果我们想要实现更具体的银行账户类型，那么就有一个自然的层次结构来对账户类型进行分组。显示 10.8 描绘了银行账户、支票账户、货币市场账户、储蓄账户和定期存款（CD）账户的这一层次结构的一部分。在层次结构中，BankAccount 是最通用的账户类型；更具体的账户类型显示在下方。箭头从特定账户类型指向更通用的账户类型。除了表示不同类型的银行账户外，每个框还对应一个我们可以在 C++ 中实现的类。

例如，支票账户可以做银行账户能做的一切（存储金额和利率），此外还允许客户存款和开具支票。同样，储蓄账户可以做银行账户能做的一切，此外还允许客户存款和取款。与支票账户不同，储蓄账户可能不允许客户开具支票。由于支票账户和储蓄账户都是银行账户的类型，它们在显示 10.8 中直接显示在 BankAccount 类下方。当我们说某个类 A 是另一个类 B 的派生类时，这意味着类 A 具有类 B 的所有功能，但还具有附加功能。在图中表示这种关系的惯例是从特定类向更通用的类绘制一个未填充的箭头。例如，在显示 10.8 中，CheckingAccount 和 SavingsAccount 类是 BankAccount 类的派生类。

## 显示 10.8 类层次结构

![](img/5a11fc34633840a56950175c34ea4b9c_629_0.png)

在 C++ 中，某个类 A 可以是另一个类 B 的派生类，而类 B 又可以是另一个类 C 的派生类，以此类推。例如，CD 账户与储蓄账户类似，只不过资金和任何已累积的利息必须在“到期”日期之后才能取出。如果在到期日之前取出资金，则会受到罚金。由于这些限制，CD 账户通常以高于储蓄账户的利率累积利息。在层次结构中，这是通过从 SavingsAccount 派生 CDAccount 来表示的。同样，货币市场账户是一种特殊的支票账户，客户通常可以开具的支票数量有限制，并且有更高的最低余额，但支付更高的利率。在层次结构中，这是通过从 CheckingAccount 派生 MoneyMarketAccount 来表示的。

派生类通常使用继承和家庭关系的隐喻来讨论。如果类 B 是类 A 的派生类，那么类 B 被称为类 A 的子类，类 A 被称为类 B 的父类。父类也被称为基类。据说派生类继承了其父类的成员函数。例如，每辆敞篷车都从所有汽车类继承了它有四个轮子这一事实。这就是为什么派生类的主题通常被称为继承的原因。

## 定义派生类

如果我们想要创建一个表示储蓄账户的类，可以先复制 BankAccount 类并将其重命名为 SavingsAccount。我们需要添加新的公共成员函数来存款和取款。虽然这种方法可行，但效率非常低，因为 SavingsAccount 类将重复 BankAccount 类中的大部分功能。这不仅浪费内存空间，还使修改变得更加困难。例如，如果我们后来决定将 update() 函数改为按日而非按年累积利息，那么我们就有两个地方需要修改：一个在 SavingsAccount 类中，另一个在 BankAccount 类中。通过将 SavingsAccount 类定义为 BankAccount 类的派生类，可以解决这些问题。SavingsAccount 类随后可以共享在 BankAccount 类中定义的成员变量和函数。我们在定义派生类时通过添加冒号，后跟关键字 public 和父类或基类的名称来指定这种关系：

```
class SavingsAccount : public BankAccount
{
public:
    SavingsAccount(int dollars, int cents, double rate);
    <Other constructors would normally go here>
    void deposit(int dollars, int cents);
    void withdraw(int dollars, int cents);
private:
};
```

请注意，我们只定义了专门与储蓄账户相关的函数和数据，在这里，即存款和取款函数。我们不需要重新定义所有与银行账户相关的变量和函数——例如存储利率、美元、美分或定义 update() 函数——因为这些成员将从 BankAccount 类继承，并且在构造 SavingsAccount 对象时会自动创建。例如，如果我们创建一个 SavingsAccount 对象，可以调用以下函数：

```cpp
SavingsAccount account(100, 50, 5.5);
account.deposit(10,25);
account.output(cout);
```

在此示例中，继承使我们能够从派生类的上下文中重用父类中定义的代码。此外，如果我们后来更改了 BankAccount 的某个函数——例如 update()——那么在程序重新编译和链接后，新代码将自动从其派生类的上下文中使用。SavingsAccount 类的实现以及用于测试存款和取款函数的 main 函数在显示 10.9 中给出。为简单起见，我们在存款和取款函数中省略了验证，例如检查负数金额，但你应该能够轻松使用一些 if 语句添加它们。

定义 SavingsAccount 类后，我们可以进一步从 SavingsAccount 派生出更专业的类。例如，要定义 CD 账户类，我们需要一个新的私有成员变量来存储到期天数，并定义访问该变量的函数：

```cpp
class CDAccount : public SavingsAccount
{
    public:
    CDAccount(int dollars, int cents, double rate,
              int days_to_maturity);
    /*Other constructors would normally go here*/
    int get_days_to_maturity();
    //Returns the number of days until the CD matures
    void decrement_days_to_maturity();
    //Subtracts one from the days_to_maturity variable
    private:
    int days_to_maturity; //Days until the CD matures
};
```

再次，我们只定义了专门与 CD 账户相关的函数和数据，在这里，即存储和操作到期天数。我们不需要重新定义所有与银行账户或储蓄账户相关的变量和函数，因为这些成员将从父类继承。例如，一旦 CDAccount 类中的函数被实现，我们就可以从 CDAccount 对象调用以下函数：

## 显示 10.9 SavingsAccount 派生类（第 1 部分，共 2 部分）

<除了 main 函数外，显示 10.6 中的所有内容都应插入此处>

```
class SavingsAccount : public BankAccount
{
public:
  SavingsAccount(int dollars, int cents, double rate);
  //Other constructors would go here
  void deposit(int dollars, int cents);
  //Adds $dollars.cents to the account balance
  void withdraw(int dollars, int cents);
  //Subtracts $dollars.cents from the account balance
private:
};
int main()
{
  SavingsAccount account(100, 50, 5.5);
  account.output(cout);
  cout << endl;
  cout << "Depositing $10.25." << endl;
  account.deposit(10,25);
  account.output(cout);
  cout << endl;
  cout << "Withdrawing $11.80." << endl;
  account.withdraw(11,80);
  account.output(cout);
  cout << endl;
  return 0;
}
SavingsAccount::SavingsAccount(int dollars, int cents, double rate):
  BankAccount(dollars, cents, rate)
{
  //deliberately empty
}
void SavingsAccount::deposit(int dollars, int cents)
{
  double balance = get_balance();
  balance += dollars;
  balance += (static_cast<double>(cents) / 100);
  int new_dollars = static_cast<int>(balance);
  int new_cents = static_cast<int>((balance - new_dollars) * 100);
```

- 冒号表示类 SavingsAccount 派生自类 BankAccount
- 只需定义新的成员函数或变量
- SavingsAccount 构造函数调用 BankAccount 构造函数。注意前面的冒号。
- deposit 函数将新金额添加到余额，并通过 set 函数更改成员变量

