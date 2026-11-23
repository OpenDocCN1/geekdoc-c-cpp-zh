

```
IL_006b: ldtoken    [System.Console]System.Console
IL_0070: call      class [System.Console]System.Type [System.Runtime]System.Type::GetTypeFromHandle(valuetype [System.Runtime]System.
RuntimeTypeHandle)
IL_0065: ldc.i4.0
IL_0066: idlil
IL_006b: callvirt  object DecompileSample.DynamicClass::DynValue
IL_0070: callvirt  class [System.Console]System.IO.TextWriter [System.Console]System.Console::get_Out()
IL_007b: call      void [System.Console]System.Console::WriteLine(class [System.Console]System.IO.TextWriter, object)
IL_0080: nop
IL_0081: ret
IL_0075: pop
IL_0076: ret
} // end of method Program::Main
```

换言之，C# 编译器为了支持 dynamic 类型做了一些额外工作。查看生成的代码，你可以看到对 System.Runtime.CompilerServices.CallSite 和 System.Runtime.CompilerServices.CallSiteBinder 的引用。

调用站点是处理运行时查找的一种类型。在运行时对 dynamic 对象进行调用时，必须有代码针对该对象来确定成员是否真正存在。调用站点会缓存这些信息，因此无需重复执行查找。如果没有这个过程，循环结构中的性能将堪忧。

CallSite 完成成员查找后，会调用 CallSiteBinder。它从调用站点获取信息，并生成表示绑定器所绑定操作的表达式树。

这里显然有很多事情在进行。为了优化看起来非常复杂的操作，已经投入了大量精力。显然，使用 dynamic 类型很有用，但也有代价。

## DynamicObject 和 ExpandoObject

如果你想创建自己的 dynamic 对象，有几种方法可选：继承自 DynamicObject 或使用 ExpandoObject。使用 DynamicObject 比使用 ExpandoObject 稍微麻烦一些，因为使用 DynamicObject 时需要重写几个方法。ExpandoObject 是一个密封类，可以直接使用。

### DynamicObject

假设有一个表示人的对象。通常，你会为名、中间名和姓定义属性。现在想象一下在运行时构建该对象的能力，系统事先不知道该对象可能具有哪些属性或可能支持哪些方法。基于 DynamicObject 的对象正是可以提供这种功能。你可能很少需要这种功能，但在此之前，C# 语言没有办法满足此类要求（代码文件 DynamicSamples/DynamicSample/WroxDynamicObject.cs）：

```csharp
public class WroxDynamicObject : DynamicObject
{
    private Dictionary<string, object> _dynamicData =
        new Dictionary<string, object>();
public override bool TryGetMember(GetMemberBinder binder, out object result)
{
    bool success = false;
    result = null;
    if (_dynamicData.ContainsKey(binder.Name))
    {
```

首先来看看 DynamicObject 长什么样（代码文件 DynamicSamples/DynamicSample/WroxDynamicObject.cs）：

在此示例中，你重写了三个方法：TrySetMember、TryGetMember 和 TryInvokeMember。

TrySetMember 将新方法、属性或字段添加到对象中。在此示例中，你将成员信息存储在 Dictionary 对象中。传入 TrySetMember 方法的 SetMemberBinder 对象包含 Name 属性，用于标识 Dictionary 中的元素。

TryGetMember 根据 GetMemberBinder 的 Name 属性从 Dictionary 中检索存储的对象。

以下是使用刚创建的新 dynamic 对象的代码（代码文件 DynamicSamples/DynamicSample/Program.cs）：

```csharp
dynamic wroxDyn = new WroxDynamicObject();
wroxDyn.FirstName = "Bugs";
wroxDyn.LastName = "Bunny";
Console.WriteLine(wroxDyn.GetType());
Console.WriteLine("{0} {1}", wroxDyn.FirstName, wroxDyn.LastName);
```

看起来很简单，但你重写的方法的调用在哪里？这就是 .NET 提供帮助的地方。DynamicObject 为你处理绑定，你只需像这些属性一直存在一样引用 FirstName 和 LastName 属性即可。

你也可以轻松添加方法。可以使用相同的 WroxDynamicObject 并向其添加 GetTomorrowDate 方法。它接受一个 DateTime 对象，并返回表示下一天的日期字符串。以下是代码：

```csharp
dynamic wroxDyn = new WroxDynamicObject();
Func<DateTime, string> GetTomorrow = today => today.AddDays(1).ToShortDateString();
wroxDyn.GetTomorrowDate = GetTomorrow;
Console.WriteLine("Tomorrow is {0}", wroxDyn.GetTomorrowDate(DateTime.Now));
```

你使用 Func<T, TResult> 创建委托 GetTomorrow。该方法委托表示对 AddDays 的调用。向传入的日期添加一天，并返回该日期的字符串。然后将委托设置为 wroxDyn 对象上的 GetTomorrowDate。最后一行调用新方法，传入当天的日期。这就是 dynamic 的神奇之处，你得到了一个带有有效方法的对象。

## ExpandoObject

ExpandoObject 的工作方式与前一节创建的 `WroxDynamicObject` 类似。区别在于你不需要重写任何方法，如以下代码示例所示（代码文件 DynamicSamples/DynamicSample/wroxDynamicObject.cs）：

```csharp
static void DoExpando()
{
    dynamic expObj = new ExpandoObject();
    expObj.FirstName = "Daffy";
    expObj.LastName = "Duck";
    Console.WriteLine("{0} {1}", expObj.FirstName, expObj.LastName);
    Func<DateTime, string> GetTomorrow = today =>
        today.AddDays(1).ToShortDateString();

    expObj.GetTomorrow = GetTomorrow;
    Console.WriteLine("Tomorrow is {0}", expObj.GetTomorrow(DateTime.Now));
    expObj.Friends = new List<Person>() { new Person() { FirstName = "Bob", LastName = "Jones" } };
    expObj.Friends.Add(new Person() { FirstName = "Robert", LastName = "Jones" });
    expObj.Friends.Add(new Person() { FirstName = "Bobby", LastName = "Jones" });
    foreach (Person friend in expObj.Friends)
        Console.WriteLine("{0} {1}", friend.FirstName, friend.LastName);
}
```

请注意，此代码与你之前所做的几乎相同。你添加了 FirstName 和 LastName 属性，添加了 GetTomorrow 函数，然后做了一件额外的事情：将 Person 对象的集合作为对象的属性添加进去。

乍一看，这似乎与使用 dynamic 类型没有区别，但有几个重要的细微差别。首先，你不能仅仅创建一个空的 dynamic 类型对象。dynamic 类型必须有东西赋给它。例如，以下代码行不通：

```csharp
dynamic obj;
dynamic obj.FirstName = "Joe";
```

如前例所示，使用 ExpandoObject 可以实现这一点。

其次，因为 dynamic 类型必须有东西赋给它，如果你进行 `GetType` 调用，它会报告分配给它的类型。例如，如果你赋给它一个 int，它会报告它是 int。使用 `ExpandoObject` 或从 `DynamicObject` 派生的对象时不会发生这种情况。

如果你需要控制 dynamic 对象中属性的添加和访问，那么继承自 `DynamicObject` 是最佳选择。使用 `DynamicObject`，你可以重写多个方法来精确控制对象与运行时的交互方式。对于其他情况，使用 dynamic 类型或 `ExpandoObject` 可能更合适。

以下是使用 dynamic 和 `ExpandoObject` 的另一个示例。假设需求是开发一个通用的逗号分隔值（CSV）文件解析工具。你无法从一次运行到下一次运行知道文件中会有什么数据，只知道值是逗号分隔的，且第一行将包含字段名。

首先，打开文件并读取流。你可以使用一个简单的辅助方法来完成此操作（代码文件 DynamicSamples/DynamicFileReader/DynamicFileHelper.cs）：

```csharp
public class DynamicFileHelper
{
    //...
    private StreamReader OpenFile(string fileName)
```

