

| 修饰符 | 适用对象 | 描述 |
|---|---|---|
| new | 函数成员 | 该成员隐藏具有相同签名的继承成员。 |
| static | 所有成员 | 该成员不针对类的特定实例操作。 |
| virtual | 仅限函数成员 | 该成员可由派生类重写。 |
| abstract | 仅限函数成员 | 定义成员签名但不提供实现的虚拟成员。 |
| override | 仅限函数成员 | 该成员重写继承的虚拟或抽象成员。 |
| sealed | 类、方法和属性 | 对于类，该类不能被继承。对于属性和方法，该成员重写继承的虚拟成员，但不能被任何派生类中的任何成员重写。必须与 override 连用。 |
| extern | 仅限静态 [DllImport] 方法 | 该成员在外部实现，使用不同的语言。 |

## 接口

如前所述，通过从接口派生，类声明其实现某些功能。因为并非所有面向对象语言都支持接口，本节详细考察 C# 对接口的实现。

本节通过展示 Microsoft 预定义的一个接口——System.IDisposable 的完整定义来说明接口。IDisposable 包含一个方法 Dispose()，旨在由类实现以清理代码：

```
public interface IDisposable
{
    void Dispose();
}
```

此代码表明，在语法上声明接口与声明抽象类几乎完全相同。但是，需要注意的是，不允许提供接口中任何成员的实现。通常，接口只能包含方法、属性、索引器和事件的声明。

您永远无法实例化接口；它仅包含其成员的签名。接口既没有构造函数（如何构造一个无法实例化的东西？），也没有字段（因为这将暗示某种内部实现）。接口定义也不允许包含运算符重载，尽管这并非因为处理它们有任何问题——没有问题；而是因为接口通常旨在作为公共契约，而拥有运算符重载会与其他 .NET 语言（例如 Visual Basic .NET）造成一些兼容性问题，后者不支持运算符重载。

在接口定义中声明成员修饰符也是不允许的。接口成员始终是隐式公共的，不能声明为 virtual 或 static。这由实现类决定。因此，实现类声明访问修饰符是完全可以的，如本节示例所示。

例如，以 IDisposable 为例。如果类想公开声明其实现 Dispose() 方法，则必须实现 IDisposable——在 C# 术语中，这意味着类从 IDisposable 派生。

```
class SomeClass : IDisposable
{
    // This class MUST contain an implementation of the
    // IDisposable.Dispose() method, otherwise
    // you get a compilation error.
    public void Dispose()
    {
        // implementation of Dispose() method
    }

    // rest of class
}
```

在此示例中，如果 SomeClass 从 IDisposable 派生但不包含与 IDisposable 中定义的完全相同签名的 Dispose() 实现，则会出现编译错误，因为该类违反了其实现 IDisposable 的约定契约。当然，编译器对类拥有 Dispose() 方法但不从 IDisposable 派生没有问题。问题在于，其他代码无法识别 SomeClass 已同意支持 IDisposable 功能。

![](img/70ec1e507fa16a933b9a183760a019c9_162_0.png)

## 定义和实现接口

本节通过开发一个遵循接口继承范式的简短程序，说明如何定义和使用接口。该示例基于银行账户。假设您正在编写代码，最终将允许银行账户之间进行计算机化转账。并且假设在此示例中，有许多公司可能实现银行账户，但它们已共同同意，任何表示银行账户的类都将实现一个接口 IBankAccount，该接口公开存取款方法以及返回余额的属性。正是这个接口将允许外部代码识别不同银行账户实现的各种银行账户类。尽管这些公司可能不想相互通信以允许账户之间的资金转账，但我们暂不引入该功能。

为保持简单，您将示例的所有代码保存在同一源文件中。当然，如果像这样的示例用于实际生活，您可以推断不同的银行账户类不仅会编译到不同的程序集，还将托管在不同银行拥有的不同机器上。这对于我们的目的来说太复杂了。但是，为了保持一些现实性，您将为不同的公司定义不同的命名空间。

首先，您需要定义 IBankAccount 接口：

```
namespace Wrox.ProCSharp
{
    public interface IBankAccount
    {
        void PayIn(decimal amount);
        bool Withdraw(decimal amount);
        decimal Balance
        {
            get;
        }
    }
}
```

请注意接口的名称 IBankAccount。按照惯例，接口名称传统上以字母 I 开头，以便您知道它是一个接口。

> 第 2 章“核心 C#”指出，在大多数情况下，.NET 使用准则不鼓励所谓的匈牙利命名法，即名称前加一个指示所定义对象类型的字母。接口是推荐使用匈牙利命名法的少数例外之一。

其理念是，您现在可以编写表示银行账户的类。这些类之间不必以任何方式相关；它们可以是完全不同的类。但是，它们都将仅凭实现 IBankAccount 接口这一事实来声明自己表示银行账户。

让我们从第一个类开始，一个由金星皇家银行运营的储蓄账户：

```
namespace Wrox.ProCSharp.VenusBank
{
    public class SaverAccount: IBankAccount
    {
        private decimal balance;
        public void PayIn(decimal amount)
        {
            balance += amount;
        }
        public bool Withdraw(decimal amount)
        {
            if (balance >= amount)
            {
                balance -= amount;
                return true;
            }
            Console.WriteLine("Withdrawal attempt failed.");
            return false;
        }
        public decimal Balance
        {
            get
            {
                return balance;
            }
        }
        public override string ToString()
        {
            return String.Format("Venus Bank Saver: Balance = {0:C}", balance);
        }
    }
}
```

此类的实现功能应该很明显。您维护一个私有字段 balance，并在存入或取出资金时调整此金额。如果因账户余额不足而导致取款尝试失败，则会显示一条错误消息。另请注意，因为您希望代码尽可能简单，所以未实现额外属性，例如账户文件夹的名称！在实际生活中，这将是非常重要的信息，但对于此示例来说，这未必要地复杂化了。

此代码中唯一真正有趣的一行是类声明：

```
public class SaverAccount : IBankAccount
```

