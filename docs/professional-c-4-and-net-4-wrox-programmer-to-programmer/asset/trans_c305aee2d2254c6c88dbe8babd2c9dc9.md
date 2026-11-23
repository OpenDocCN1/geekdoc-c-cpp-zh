

方法 Swap<T>() 将 T 定义为用于两个参数和一个变量 temp 的泛型类型：

```
void Swap<T>(ref T x, ref T y)
{
    T temp;
    temp = x;
    x = y;
    y = temp;
}
```

可以通过在方法调用时指定泛型类型来调用泛型方法：

```
int i = 4;
int j = 5;
Swap<int>(ref i, ref j);
```

但是，因为 C# 编译器可以通过调用 Swap() 方法获取参数的类型，所以在方法调用时不需要指定泛型类型。泛型方法的调用与非泛型方法一样简单：

```
int i = 4;
int j = 5;
Swap(ref i, ref j);
```

## 泛型方法示例

下面是一个使用泛型方法累加集合中所有元素的示例。为了展示泛型方法的特性，使用了包含 Name 和 Balance 属性的以下 Account 类：

```
public class Account
{
    public string Name { get; private set; }
    public decimal Balance { get; private set; }

    public Account(string name, decimal balance)
    {
        this.Name = name;
        this.Balance = balance;
    }
}
```

代码片段 GenericMethods/Account.cs

所有需要累加余额的账户都被添加到类型为 List<Account> 的 accounts 列表中：

```
var accounts = new List<Account>()
{
    new Account("Christian", 1500),
    new Account("Stephanie", 2200),
    new Account("Angela", 1800)
};
```

代码片段 GenericMethods/Program.cs

累加所有 Account 对象的传统方法是使用 foreach 语句遍历所有 Account 对象，如下所示。因为 foreach 语句使用 IEnumerator 接口来遍历集合的元素，所以 AccumulateSimple() 方法的参数类型为 IEnumerable。foreach 语句适用于实现 IEnumerable 的每个对象。这样一来，AccumulateSimple() 方法可以与实现接口 IEnumerable<Account> 的所有集合类一起使用。在此方法的实现中，直接访问 Account 对象的 Balance 属性：

```
public static class Algorithm
{
    public static decimal AccumulateSimple(IEnumerable<Account> source)
    {
        decimal sum = 0;
        foreach (Account a in source)
        {
            sum += a.Balance;
        }
        return sum;
    }
}
```

代码片段 GenericMethods/Algorithm.cs

AccumulateSimple() 方法的调用方式如下：

```
decimal amount = Algorithm.AccumulateSimple(accounts);
```

## 带约束的泛型方法

第一种实现的问题是它仅适用于 Account 对象。可以通过使用泛型方法来避免此问题。

Accumulate() 方法的第二个版本接受实现 IAccount 接口的任何类型。如前面在泛型类中所见，泛型类型可以使用 where 子句进行限制。与泛型类使用的相同子句也可用于泛型方法。Accumulate() 方法的参数已更改为 IEnumerable<T>。IEnumerable<T> 是由泛型集合类实现的泛型接口：

```
public static decimal Accumulate<TAccount>(IEnumerable<TAccount> source)
    where TAccount: IAccount
{
    decimal sum = 0;
    foreach (TAccount a in source)
    {
        sum += a.Balance;
    }
    return sum;
}
```

代码片段 GenericMethods/Algorithm.cs

Account 类现在已重构为实现 IAccount 接口：

```
public class Account: IAccount
{
    //...
}
```

代码片段 GenericMethods/Account.cs

IAccount 接口定义了只读属性 Balance 和 Name：

```
public interface IAccount
{
    decimal Balance { get; }
    string Name { get; }
}
```

代码片段 GenericMethods/IAccount.cs

可以通过将 Account 类型定义为泛型类型参数来调用新的 Accumulate() 方法：

```
decimal amount = Algorithm.Accumulate<Account>(accounts);
```

代码片段 GenericMethods/Program.cs

因为编译器可以从方法的参数类型自动推断泛型类型参数，所以可以这样调用 Accumulate() 方法：

```
decimal amount = Algorithm.Accumulate(accounts);
```

## 带委托的泛型方法

要求泛型类型实现 IAccount 接口可能过于严格。下面的示例暗示了如何通过传递泛型委托来更改 Accumulate() 方法。第 8 章将详细介绍如何使用泛型委托以及如何使用 Lambda 表达式。

此 Accumulate() 方法使用两个泛型参数 T1 和 T2。T1 用于实现 IEnumerable<T1> 参数的集合，即方法的第一个参数。第二个参数使用泛型委托 Func<T1, T2, TResult>。在这里，第二个和第三个泛型参数均为相同的 T2 类型。需要传递一个具有两个输入参数（T1 和 T2）且返回类型为 T2 的方法：

```
public static T2 Accumulate<T1, T2>(IEnumerable<T1> source,
 Func<T1, T2, T2> action)
{
 T2 sum = default(T2);
 foreach (T1 item in source)
 {
 sum = action(item, sum);
 }
 return sum;
 }
```

代码片段 GenericMethods/Algorithm.cs

调用此方法时，需要指定泛型参数类型，因为编译器无法自动推断。对于方法的第一个参数，分配的 accounts 集合类型为 IEnumerable<Account>。对于第二个参数，使用了一个定义两个类型为 Account 和 decimal 的参数并返回 decimal 的 Lambda 表达式。Accumulate() 方法会对每个项调用此 Lambda 表达式：

```
decimal amount = Algorithm.Accumulate<Account, decimal>(
 accounts, (item, sum) => sum += item.Balance);
```

代码片段 GenericMethods/Program.cs

暂时不要为这种语法而苦恼。示例代码应能让你一窥扩展 Accumulate() 方法的可能方式。第 8 章将详细介绍 Lambda 表达式。

## 泛型方法专用化

泛型方法可以重载以定义特定类型的专用化。这对于带有泛型参数的方法也适用。Foo() 方法定义了两个版本。第一个接受泛型参数；第二个是针对 int 参数的专用版本。在编译时，会选择最佳匹配。如果传递 int，则选择带有 int 参数的方法。对于任何其他参数类型，编译器会选择方法的泛型版本：

```
public class MethodOverloads
{
    public void Foo<T>(T obj)
    {
        Console.WriteLine("Foo<T>(T obj), obj type: {0}", obj.GetType().Name);
    }

    public void Foo(int x)
    {
        Console.WriteLine("Foo(int x)");
    }

    public void Bar<T>(T obj)
    {
        Foo(obj);
    }
}
```

代码片段 Specialization/Program.cs

现在可以使用任何参数类型调用 Foo() 方法。示例代码向该方法传递了一个 int 和一个 string：

```
static void Main()
{
    var test = new MethodOverloads();
    test.Foo(33);
    test.Foo("abc");
}
```

代码片段 GenericMethods/Program.cs

运行程序，你可以从输出中看到选择了最佳匹配的方法：

Foo(int x)
Foo<T>(T obj), obj type: String

需要注意的是，被调用的方法是在编译时而非运行时确定的。可以通过添加一个调用 Foo() 方法并传递泛型参数值的泛型 Bar() 方法来轻松演示这一点：

```
public class MethodOverloads
{
    // ...

    public void Bar<T>(T obj)
    {
        Foo(obj);
    }
}
```

Main() 方法现在已更改为调用 Bar() 方法并传递一个 int 值：

```
static void Main()
{
    var test = new MethodOverloads();
    test.Bar(44);
}
```

从控制台输出可以看到，Bar() 方法选择了泛型 Foo() 方法，而不是带有 int 参数的重载。原因是编译器在编译时选择由 Bar() 方法调用的方法。因为 Bar() 方法定义了一个泛型

