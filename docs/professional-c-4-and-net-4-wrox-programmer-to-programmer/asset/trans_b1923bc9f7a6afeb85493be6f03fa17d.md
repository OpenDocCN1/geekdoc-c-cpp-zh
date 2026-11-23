

- 哈希码值应均匀分布在 int 可存储的整个数字范围内。

- 哈希码在对象的整个生命周期内不应更改。

> 字典的良好性能取决于 GetHashCode() 方法的良好实现。

将哈希码值均匀分布在整数范围内的原因是什么？如果两个键返回的哈希值产生相同的索引，字典类需要开始查找最近的可用空闲位置来存储第二个项目——并且以后检索该项目时也需要进行一些搜索。这显然会损害性能，而且很明显，如果很多键返回相同的哈希码值，那么字典类的性能问题就更可能发生。然而，由于 Microsoft 算法部分的工作方式，当计算出的哈希值在 int.MinValue 和 int.MaxValue 之间均匀分布时，这种风险被最小化。

除了实现 GetHashCode() 之外，键类型还必须实现 IEquatable<T> 接口或重写 Object 类的 Equals() 方法。因为不同的键对象可能返回相同的哈希码，所以字典在比较键时使用 Equals() 方法。字典检查两个键 A 和 B 是否相等；它调用 A.Equals(B)。这意味着你必须确保以下内容始终为真：

如果 A.Equals(B) 为 true，那么 A.GetHashCode() 和 B.GetHashCode() 必须始终返回相同的哈希码。

这可能看起来是一个相当微妙的点，但它至关重要。如果你想出某种方法重写这些方法，使上述语句不始终为真，那么使用此类实例作为键的字典就根本无法正常工作。相反，你会发现一些奇怪的事情发生。例如，你可能将一个对象放入字典，然后发现你永远无法检索它，或者你可能尝试检索一个条目却返回了错误的条目。

> 出于这个原因，如果你为 Equals() 提供了重写但没有为 GetHashCode() 提供重写，C# 编译器会显示编译警告。

对于 System.Object，此条件为真，因为 Equals() 只是比较引用，而 GetHashCode() 实际上返回仅基于对象地址的哈希。这意味着基于不重写这些方法的键的哈希表将正确工作。然而，这种做法的问题是，只有当键是同一个对象时才被视为相等。这意味着当你将一个对象放入字典时，你必须保留对键的引用。你不能稍后简单地实例化另一个具有相同值的键对象。如果你不重写 Equals() 和 GetHashCode()，该类型在字典中使用就不太方便。

顺便说一句，System.String 实现了 IEquatable<T> 接口并适当重载了 GetHashCode()。Equals() 提供值比较，而 GetHashCode() 返回基于字符串值的哈希。字符串可以方便地用作字典中的键。

Int32 等数字类型也实现了 IEquatable<T> 接口并重载了 GetHashCode()。然而，这些类型返回的哈希码只是映射到值。如果你想用作键的数字没有分布在整数的可能值周围，那么使用整数作为键就不能满足均匀分布键值以获得最佳性能的规则。Int32 并非旨在用于字典中。

如果你需要使用一个不实现 IEquatable<T> 的键类型，并根据存储在字典中的键值重写 GetHashCode，你可以创建一个实现 IEqualityComparer<T> 接口的比较器。IEqualityComparer<T> 定义了带有传入对象参数的 GetHashCode() 和 Equals() 方法，因此你可以提供不同于对象类型本身的实现。Dictionary<TKey, TValue> 构造函数的一个重载允许传入实现 IEqualityComparer<T> 的对象。如果将此类对象分配给字典，则该类用于生成哈希码和比较键。

## 字典示例

字典示例是一个设置员工字典的程序。字典由 EmployeeId 对象索引，字典中存储的每个项目都是一个 Employee 对象，用于存储员工的详细信息。

结构 EmployeeId 被实现以定义用于字典中的键。该结构体的成员是员工的前缀字符和数字。这两个变量都是只读的，并且只能在构造函数中初始化。字典中的键不应该被更改，这种方式可以保证这一点。字段在构造函数中填充。ToString() 方法被重载以获取员工 ID 的字符串表示。作为键类型所要求的，EmployeeId 实现了 IEquatable<T> 接口并重载了 GetHashCode() 方法。

```
[Serializable]
public class EmployeeIdException : Exception
{
    public EmployeeIdException(string message) : base(message) { }
}

[Serializable]
public struct EmployeeId : IEquatable<EmployeeId>
{
    private readonly char prefix;
    private readonly int number;

    public EmployeeId(string id)
    {
        if (id == null) throw new ArgumentNullException("id");

        prefix = (id.ToUpper())[0];
        int numLength = id.Length - 1;

        try
        {
            number = int.Parse(id.Substring(1, numLength > 6 ? 6 : numLength));
        }
        catch (FormatException)
        {
            throw new EmployeeIdException("Invalid EmployeeId format");
        }
    }

    public override string ToString()
    {
        return prefix.ToString() + string.Format("{0,6:000000}", number);
    }

    public override int GetHashCode()
    {
        return (number ^ number << 16) * 0x15051505;
    }

    public bool Equals(EmployeeId other)
    {
        if (other == null) return false;

        return (prefix == other.prefix && number == other.number);
    }
    public override bool Equals(object obj)
    {
        return Equals((EmployeeId)obj);
    }
    public static bool operator ==(EmployeeId left, EmployeeId right)
    {
        return left.Equals(right);
    }
    public static bool operator !=(EmployeeId left, EmployeeId right)
    {
        return !(left == right);
    }
}
```

代码片段 DictionarySample/EmployeeId.cs

由 IEquatable<T> 接口定义的 Equals() 方法比较两个 EmployeeId 对象的值，如果两个值相同则返回 true。除了实现 IEquatable<T> 接口的 Equals() 方法之外，你还可以重写 Object 类的 Equals() 方法：

```
public bool Equals(EmployeeId other)
{
    if (other == null) return false;
    return (prefix == other.prefix && number == other.number);
}
```

对于 number 变量，员工预期的值从 1 到大约 190,000。这并未填满整数的范围。GetHashCode() 使用的算法将数字左移 16 位，然后与原始数字进行异或运算，最后将结果乘以十六进制值 15051505。哈希码在整数范围内分布相当均匀：

```
public override int GetHashCode()
{
    return (number ^ number << 16) * 0x15051505;
}
```

> 在互联网上，你可以找到许多在整数范围内分布更好的更复杂的算法。你也可以使用字符串的 GetHashCode() 方法来返回哈希。

Employee 类是一个简单的实体类，包含员工的姓名、薪水和 ID。构造函数初始化所有值，ToString() 方法返回实例的字符串表示。ToString() 的实现使用格式字符串来创建字符串表示，出于性能原因：

```
[Serializable]
public class Employee
{
    private string name;
    private decimal salary;
```

