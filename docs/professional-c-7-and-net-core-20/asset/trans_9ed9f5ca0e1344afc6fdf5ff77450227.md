

public void PayIn(decimal amount) => _balance += amount;
public bool Withdraw(decimal amount)
{
    if (_balance >= amount)
    {
        _balance -= amount;
        return true;
    }
    Console.WriteLine("Withdrawal attempt failed.");
    return false;
}
public decimal Balance => _balance;
public override string ToString() =>
    $"Venus Bank Saver: Balance = {_balance:G,C}";
}

这个类的实现应该一目了然。你维护一个名为 balance 的私有字段，并在存入或取出资金时调整该金额。如果因余额不足导致取款尝试失败，则会显示一条错误消息。还要注意，由于我们尽可能保持代码简单，因此没有实现额外属性，例如账户持有人的姓名！当然，在现实生活中这是必需的信息，但对于本示例来说，这未免过于复杂了。

这段代码中唯一真正有趣的一行是类声明：

```
public class SaverAccount : BankAccount
```

你已声明 SaverAccount 派生自一个接口 IBankAccount，并且没有显式指定任何其他基类（这意味着 SaverAccount 直接派生自 System.Object）。顺便说一句，从接口派生与从类派生完全独立。

从 IBankAccount 派生意味着 SaverAccount 获得 IBankAccount 的所有成员；但由于接口并未实际实现其任何方法，SaverAccount 必须为所有方法提供自己的实现。如果缺少任何实现，编译器一定会报错，你可以放心。还要回顾一下，接口只是指示其成员的存在。由类来决定是否要将其中任何成员设为虚拟或抽象（不过，抽象函数仅在类本身为抽象时才允许）。对于本示例，你没有理由将任何接口函数设为虚拟。

为了说明不同类如何实现同一接口，假设木星行星银行也实现了一个类来表示其银行账户之一——金账户（代码文件 Using Interfaces/JupiterBank.cs）：

```
namespace Wrox.ProCSharp.JupiterBank
{
    public class GoldAccount : IBankAccount
    {
        // ...
    }
}
```

此处未介绍 GoldAccount 类的详细信息；在示例代码中，它基本上与 SaverAccount 的实现相同。我们强调，GoldAccount 与 SaverAccount 没有任何关联，只是它们恰好都实现了同一接口。

现在你有了这些类，可以对它们进行测试。首先需要一些 using 声明：

```
using Wrox.ProCSharp;
using Wrox.ProCSharp.VenusBank;
using Wrox.ProCSharp.JupiterBank;
```

现在你需要一个 Main 方法（代码文件 UsingInterfaces/Program.cs）：

```
namespace Wrox.ProCSharp
{
    class Program
    {
        static void Main()
        {
            IBankAccount venusAccount = new SaverAccount();
            IBankAccount jupiterAccount = new GoldAccount();
            venusAccount.PayIn(200);
            venusAccount.Withdraw(100);
            Console.WriteLine(venusAccount.ToString());
            jupiterAccount.PayIn(500);
            jupiterAccount.Withdraw(600);
            jupiterAccount.Midnight();
            Console.WriteLine(jupiterAccount.ToString());
        }
    }
}
```

这段代码生成以下输出：

```
> BankAccounts
Venus Bank Saver: Balance = $100.00
Withdrawal attempt failed.
Jupiter Bank Saver: Balance = $400.00
```

关于这段代码需要注意的主要点是，你将两个引用变量都声明为 IBankAccount 引用。这意味着它们可以指向实现该接口的任何类的任何实例。然而，这也意味着你只能通过这些引用调用属于该接口的方法——如果你想调用类实现但不属于接口的任何方法，则需要将引用强制转换为适当的类型。在示例代码中，你能够在没有任何显式强制转换的情况下调用 ToString（IBankAccount 未实现），纯粹是因为 ToString 是 System.Object 方法，因此 C# 编译器知道任何类都会支持它（换句话说，从任何接口到 System.Object 的强制转换是隐式的）。第 6 章“运算符和强制转换”介绍了执行强制转换的语法。

接口引用在各方面都可以像类引用一样处理——但接口引用的强大之处在于它可以引用实现该接口的任何类。例如，这允许你形成接口数组，数组中的每个元素都是不同的类：

```
IBankAccount[] accounts = new IBankAccount[2];
accounts[0] = new SaverAccount();
accounts[1] = new GoldAccount();
```

不过，请注意，如果你尝试这样做，会得到编译器错误：

```
accounts[1] = new SomeOtherClass(); // SomeOtherClass does NOT implement
// IBankAccount. WRONG!
```

前面的代码会导致类似这样的编译错误：

```
Cannot implicitly convert type 'Wrox.ProCSharp.SomeOtherClass' to
'Wrox.ProCSharp.IBankAccount'
```

## 接口继承

接口可以像类一样相互继承。通过定义一个新接口 ITransferBankAccount 来说明这一概念，它具有与 IBankAccount 相同的功能，但还定义了一个方法，用于直接向另一个账户转账（代码文件 UsingInterfaces/ITransferBankAccount）：

```
namespace Wrox.ProCSharp
{
 public interface ITransferBankAccount : IBankAccount
 {
 bool TransferTo(IBankAccount destination, decimal amount);
 }
 }
```

由于 ITransferBankAccount 派生自 IBankAccount，它获得了 IBankAccount 的所有成员以及其自身的成员。这意味着，任何实现（派生自）ITransferBankAccount 的类都必须实现 IBankAccount 的所有方法，以及 ITransferBankAccount 定义的新 TransferTo 方法。未能实现所有这些方法会导致编译错误。

请注意，TransferTo 方法为目标账户使用了 IBankAccount 接口引用。这说明了接口的有用性：在实现并调用此方法时，你不需要知道正在向其转账的对象是什么类型——你只需要知道该对象实现了 IBankAccount。

为了说明 ITransferBankAccount，假设木星行星银行也提供一个活期账户。CurrentAccount 类的大部分实现与 SaverAccount 和 GoldAccount 的实现相同（同样，这只是为了保持示例简单——通常情况并非如此），因此在以下代码中仅突出显示差异（代码文件 UsingInterfaces/JupiterBank.cs）：

```
public class CurrentAccount : ITransferBankAccount
{
 private decimal balance;
 public void PayIn(decimal amount) => _balance += amount;
 public bool Withdraw(decimal amount)
 {
 if (_balance >= amount)
 {
 _balance -= amount;
 return true;
 }
 Console.WriteLine("Withdrawal attempt failed.");
 return false;
 }
 public decimal Balance => _balance;
 public bool TransferTo(IBankAccount destination, decimal amount)
 {
 bool result = Withdraw(amount);
 if (result)
 {
 destination.PayIn(amount);
 }
 return result;
 }
 public override string ToString() =>
 $"*Jupiter Bank Current Account: Balance = {_balance,6:C}";
}
```

可以使用以下代码演示该类：

```
static void Main()
{
 IBankAccount venusAccount = new SaverAccount();
 ITransferBankAccount jupiterAccount = new CurrentAccount();
 venusAccount.PayIn(200);
 jupiterAccount.PayIn(500);
 jupiterAccount.TransferTo(venusAccount, 100);
 Console.WriteLine(venusAccount.ToString());
 Console.WriteLine(jupiterAccount.ToString());
}
```

前面的代码生成以下输出，你可以验证，这显示已转账正确的金额：

```
> CurrentAccount
> Venus Bank Saver: Balance = $300.00
> Jupiter Bank Current Account: Balance = $400.00
```

## is 和 as 运算符

在结束关于接口和类继承的讨论之前，我们需要了解两个与继承相关的重要运算符：is 和 as 运算符。

你已经看到，可以将特定类型的对象直接赋值给基类或接口——前提是该类型在层次结构中具有直接关系。例如，之前创建的 SaverAccount 可以直接赋值给 IBankAccount，因为 SaverAccount 类型实现了接口 IBankAccount：

```
IBankAccount venusAccount = new SaverAccount();
```

如果你有一个接受 object 类型的方法，并且想要访问 IBankAccount 成员怎么办？object 类型没有 IBankAccount 接口的成员。你可以进行强制转换。将对象（也可以使用任何接口类型的参数并将其强制转换为所需的类型）强制转换为 IBankAccount 并使用它：

```
public void WorkWithManyDifferentObjects(object o)
{
    IBankAccount account = (IBankAccount)o;
    // work with the account
}
```

只要你始终向此方法提供 IBankAccount 类型的对象，这就会正常工作。当然，如果接受 object 类型的对象，就会出现传递无效对象的情况。这时你会得到 InvalidCastException。在正常情况下接受异常绝不是个好主意。你可以在第 14 章中阅读更多相关内容。这时 is 和 as 运算符就派上用场了。

与其直接进行强制转换，不如先检查参数是否实现了接口 IBankAccount。as 运算符的工作方式类似于强制转换运算符——在类层次结构中——它返回对对象的引用。但是，它永远不会抛出 InvalidCastException。相反，如果对象不是所要求的类型，此运算符返回 null。在此，在使用引用之前验证是否为 null 是个好主意；否则，稍后使用以下引用时会抛出 NullReferenceException：

```
public void WorkWithManyDifferentObjects(object o)
{
    IBankAccount account = o as IBankAccount;
    if (account != null)
    {
        // work with the account
    }
}
```

与使用 as 运算符不同，你可以使用 is 运算符。is 运算符根据条件是否满足以及对象是否为指定类型，返回 true 或 false。如果条件为 true，则生成的对象会写入声明为匹配类型的变量中，如以下代码片段所示：

```
public void WorkWithManyDifferentObjects(object o)
{
    if (o is IBankAccount account)
```

