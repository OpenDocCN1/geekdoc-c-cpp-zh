

如果 traditionalTeams 包含在 companyTeams 中，情况正是如此；IsSupersetOf 验证 traditionalTeams 相对于 companyTeams 是否有任何额外元素：

```csharp
if (traditionalTeams.IsSubsetOf(companyTeams))
{
    Console.WriteLine("traditionalTeams is subset of companyTeams");
}
```

```csharp
if (companyTeams.IsSupersetOf(traditionalTeams))
{
    Console.WriteLine("companyTeams is a superset of traditionalTeams");
}
```

此验证的输出如下：

```
traditionalTeams is a subset of companyTeams
companyTeams is a superset of traditionalTeams
```

Williams 也是一支传统车队，因此此团队被添加到 traditionalTeams 集合中：

```csharp
traditionalTeams.Add("Williams");
if (privateTeams.Overlaps(traditionalTeams))
{
    Console.WriteLine("At least one team is the same with the " +
        "traditional and private teams");
}
```

因为存在重叠，结果如下：

```
At least one team is the same with the traditional and private teams.
```

引用新 SortedSet<string> 的变量 allTeams 通过调用 UnionWith 方法，用 companyTeams、privateTeams 和 traditionalTeams 的并集填充：

```csharp
var allTeams = new SortedSet<string>(companyTeams);
allTeams.UnionWith(privateTeams);
allTeams.UnionWith(traditionalTeams);

Console.WriteLine();
Console.WriteLine("all Teams");
foreach (var team in allTeams)
{
    Console.WriteLine(team);
}
```

这里返回了所有车队，但每个车队仅列出一次，因为集合只包含唯一值；并且因为容器是 SortedSet<string>，结果是有序的：

- Ferrari
- Force India
- Lotus
- McLaren
- Mercedes
- Red Bull
- Sauber
- Toro Rosso
- Williams

ExceptWith 方法从 allTeams 集合中移除所有私有车队：

```csharp
allTeams.ExceptWith(privateTeams);
Console.WriteLine();
Console.WriteLine("No private team left");
foreach (var team in allTeams)
{
    Console.WriteLine(team);
}
```

集合中剩余的元素不包含任何私有车队：

- Ferrari
- McLaren
- Mercedes

## 可观察集合

如果您需要在集合中的项被移除或添加时获取信息，可以使用 ObservableCollection<T> 类。此类是为 WPF 定义的，以便 UI 得知集合更改；因此，此类定义在程序集 WindowsBase 中，您需要引用它。此类的命名空间是 System.Collections.ObjectModel。

ObservableCollection<T> 派生自基类 Collection<T>，该基类可用于创建自定义集合，并且内部使用 List<T>。从基类中，虚方法 SetItem 和 RemoveItem 被重写以触发 CollectionChanged 事件。此类的客户端可以通过使用接口 INotifyCollectionChanged 注册到此事件。

下一个示例演示使用 ObservableCollection<string>，其中方法 Data_CollectionChanged 注册到 CollectionChanged 事件。两个项被添加到末尾——一个项被插入，一个项被移除（代码文件 ObservableCollectionSample/Program.cs）：

```csharp
var data = new ObservableCollection<string>();
data.CollectionChanged += data_CollectionChanged;
data.Add("One");
data.Add("Two");
data.Insert(1, "Three");
data.Remove("One");
```

方法 Data_CollectionChanged 接收包含集合更改信息的 NotifyCollectionChangedEventArgs。Action 属性提供项是否被添加或移除的信息。对于移除的项，OldItems 属性被设置并列出移除的项。对于添加的项，NewItems 属性被设置并列出新项：

```csharp
static void Data_CollectionChanged(object sender,
    NotifyCollectionChangedEventArgs e)
{
    Console.WriteLine("action: {0}", e.Action.ToString());
    if (e.OldItems != null)
    {
        Console.WriteLine("starting index for old item(s): {0}",
            e.OldStartingIndex);
        Console.WriteLine("old item(s):");
        foreach (var item in e.OldItems)
        {
            Console.WriteLine(item);
        }
    }
    if (e.NewItems != null)
    {
        Console.WriteLine("starting index for new item(s): {0}",
            e.NewStartingIndex);
        Console.WriteLine("new item(s): {0}", e.NewItems[0]);
        foreach (var item in e.NewItems)
        {
            Console.WriteLine(item);
        }
        Console.WriteLine();
    }
}
```

运行应用程序会产生以下输出。首先，项 One 和 Two 被添加到集合中，因此显示索引为 0 和 1 的 Add 操作。第三个项 Three 被插入到位置 1，因此显示索引为 1 的 Add 操作。最后，项 One 被移除，如操作 Remove 和索引 0 所示：

```
action: Add
starting index for new item(s): 0
new item(s):
One
action: Add
starting index for new item(s): 1
new item(s):
Two
action: Add
starting index for new item(s): 1
new item(s):
Three
action: Remove
starting index for old item(s): 0
old item(s):
One
```

## 位数组

如果您需要处理若干位，可以使用类 BitArray 和结构 BitVector32。BitArray 位于命名空间 System.Collections 中；BitVector32 在命名空间 System.Collections.Specialized 中。这两种类型之间最重要的区别是 BitArray 可调整大小，如果您事先不知道所需位数，这很有用，并且它可以包含大量位。BitVector32 是基于栈的，因此速度更快。BitVector32 仅包含 32 位，存储在一个整数中。

### 位数组

类 BitArray 是引用类型，包含一个 int 数组，每 32 位使用一个新整数。此类的成员在下表中描述。

| BitArray 成员 | 描述 |
|---|---|
| Count Length | Count 和 Length 的 get 访问器都返回数组中的位数。使用 Length 属性，您还可以定义新大小并调整集合大小。 |
| Item Get Set | 您可以使用索引器读取和写入数组中的位。索引器的类型为 bool。除了使用索引器，您还可以使用 Get 和 Set 方法访问数组中的位。 |
| SetAll | SetAll 方法根据传递给该方法的参数设置所有位的值。 |
| Not | Not 方法生成数组中所有位的反码。 |
| And Or Xor | 使用 And、Or 和 Xor 方法，您可以组合两个 BitArray 对象。And 方法执行二进制 AND，仅当两个输入数组的位都设置时，结果位才被设置。Or 方法执行二进制 OR，如果一个或两个输入数组的位被设置，结果位才被设置。Xor 方法是异或 OR，仅当一个输入位被设置时，结果才被设置。 |

辅助方法 DisplayBits 遍历 BitArray 并向控制台显示 1 或 0，具体取决于位是否被设置（代码文件 BitArraySample/Program.cs）：

```csharp
static void DisplayBits(BitArray bits)
{
    foreach (bool bit in bits)
    {
        Console.Write(bit ? 1 : 0);
    }
}
```

演示 BitArray 类的示例创建一个包含 8 位的位数组，索引从 0 到 7。SetAll 方法将所有 8 位设置为 true。然后 Set 方法将位 1 更改为 false。除了使用 Set 方法，您还可以使用索引器，如索引 5 和 7 所示：

```csharp
var bits1 = new BitArray(8);
bits1.SetAll(true);
bits1.Set(1, false);
bits1[5] = false;
bits1[7] = false;
Console.Write("initialized: ");
DisplayBits(bits1);
Console.WriteLine();
```

这是初始化位的显示结果：

initialized: 10111010

Not 方法生成 BitArray 位的反码：

```csharp
Console.Write("not ");
DisplayBits(bits1);
bits1.Not();
Console.Write("is now ");
DisplayBits(bits1);
Console.WriteLine();
```

not 的结果是所有位反转。如果位为 true，则变为 false；如果位为 false，则变为 true：

```
not 10111010 = 01000101
```

在以下示例中，创建一个新的 BitArray。使用构造函数，变量 bits1 用于初始化数组，因此新数组具有相同的值。然后将位 0、1 和 4 的值设置为不同的值。在使用 Or 方法之前，显示位数组 bits1 和 bits2。Or 方法更改 bits1 的值：

```csharp
var bits2 = new BitArray(bits1);
bits2[0] = true;
bits2[1] = false;
bits2[2] = false;
bits2[3] = true;
bits2[4] = true;
DisplayBits(bits1);
Console.Write(" or ");
DisplayBits(bits2);
Console.Write(" = ");
DisplayBits(bits1);
Console.WriteLine();
```

使用 Or 方法，位集取自两个输入数组。在结果中，如果位在第一个或第二个数组中被设置，则该位被设置：

```
01000101 or 11001011 = 11001111
```

接下来，使用 And 方法对 bits2 和 bits1 进行操作：

```csharp
DisplayBits(bits2);
Console.Write(" and ");
DisplayBits(bits1);
Console.Write(" = ");
Console.WriteLine();
bits2.And(bits1);
DisplayBits(bits2);
Console.WriteLine();
```

And 方法的结果仅设置在两个输入数组中都设置了位的位：

```
10001011 and 11001011 = 10001011
```

最后，使用 Xor 方法进行异或 OR：

```csharp
DisplayBits(bits1);
Console.Write(" xor ");
DisplayBits(bits2);
Console.Write(" = ");
bits1.Xor(bits2);
DisplayBits(bits1);
Console.WriteLine();
```

使用 Xor 方法，结果位仅在第一个或第二个输入中设置了位但不同时才被设置：

```
11001101 xor 10010011 = 01000000
```

