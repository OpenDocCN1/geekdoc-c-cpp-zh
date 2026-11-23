

ScriptSource source = pyEng.CreateScriptSourceFromFile(scriptToUse);
ScriptScope scope = pyEng.CreateScope();
scope.SetVariable("prodCount", Convert.ToInt32(totalItems.Text));
scope.SetVariable("totalAmt", Convert.ToDecimal(totalAmt.Text));
source.Execute(scope);
label5.Content = scope.GetVariable("retAmt").ToString();
}

code snippet Window1.xaml.cs

第一部分只是确定要应用哪个脚本，是 AmountDisc.py 还是 CountDisc.py。AmountDisc.py 根据购买金额进行折扣：

```
discAmt = .25
if amt > 25.00:
    retAmt = amt-(amt*discAmt)
```

应用折扣所需的最低金额为 25.00 美元。如果金额低于该数额，则不应用折扣，否则应用 25% 的折扣。

CountDisc.py 根据购买的商品数量应用折扣：

```
discCount = 5
discAmt = .1
if prodCount > discCount:
    retAmt = amt-(amt*discAmt)
```

在此 Python 脚本中，购买的商品数量必须超过 5 件，才能对总成本应用 10% 的折扣。

下一部分是设置 ScriptRuntime 环境。执行四个特定步骤：创建 ScriptRuntime 对象、设置适当的 ScriptEngine、创建 ScriptSource 和创建 ScriptScope。

ScriptRuntime 对象是托管的起点或基础。它拥有托管环境的全局状态。ScriptRuntime 使用 CreateFromConfiguration 静态方法创建。app.config 的样子如下：

```
<configuration>
<configSections>
<section name="Microsoft.scripting"
type="Microsoft.Scripting.Hosting.Configuration.Section,
Microsoft.Scripting,
Version=1.0.0.0,
Culture=neutral,
PublicKeyToken=null"
requirePermission="false" />
</configSections>
<microsoft.scripting>
<languages>
<language
name="IronPython.Python.py"
extensions=".py"
displayName="IronPython 2.6 Alpha"
type="IronPython.Runtime.PythonContext,
IronPython,
Version=2.6.0.1,
Culture=neutral,
PublicKeyToken=null" />
```

```
</languages>
</microsoft.scripting>
</configuration>
```

代码为“microsoft.scripting”定义了一个节，并为 IronPython 语言引擎设置了几个属性。

接下来，从 ScriptRuntime 获取对 ScriptEngine 的引用。在示例中，您指定要使用 Python 引擎，但 ScriptRuntime 本来可以根据脚本的 py 扩展名自行确定这一点。

ScriptEngine 负责执行脚本代码。有几种方法可以从文件或代码片段执行脚本。ScriptEngine 还为您提供 ScriptSource 和 ScriptScope。

ScriptSource 对象让您可以访问脚本。它表示脚本的源代码。使用它，您可以操作脚本的源代码。从磁盘加载它，逐行解析它，甚至将脚本编译为 CompiledCode 对象。如果同一脚本多次执行，这非常方便。

ScriptScope 对象本质上是一个命名空间。要向脚本传入或传出值，您需要将变量绑定到 ScriptScope。在示例中，您调用 SetVariable 方法将 prodCount 变量和 amt 变量传入 Python 脚本。这些值来自 totalItems 文本框和 totalAmt 文本框。使用 GetVariable 方法从脚本中检索计算出的折扣。在此示例中，retAmt 变量包含您要查找的值。

在 CalcTax 按钮中，您将了解如何在 Python 对象上调用方法。CalcTax.py 脚本是一个非常简单的方法，它接受一个输入值，添加 7.5% 的税，并返回新值。代码如下：

```
def CalcTax(amount):
    return amount * 1.075
```

调用 CalcTax 方法的 C# 代码如下：

```
private void button2_Click(object sender, RoutedEventArgs e)
{
    ScriptRuntime scriptRuntime = ScriptRuntime.CreateFromConfiguration();
    dynamic calcRate = scriptRuntime.UseFile("CalcTax.py");
    label6.Content = calcRate.CalcTax(Convert.ToDecimal(label5.Content)).ToString();
}
```

一个非常简单的过程。您再次使用与之前相同的配置设置创建 ScriptRuntime 对象。calcRate 是一个 ScriptScope 对象。您将其定义为 dynamic，以便可以轻松调用 CalcTax 方法。这是 dynamic 类型如何让生活变得更轻松的一个示例。

## DYNAMICOBJECT 和 EXPANDOOBJECT

如果您想创建自己的动态对象，有几种选择：继承自 DynamicObject 或使用 ExpandoObject。使用 DynamicObject 会多一些工作，因为您需要重写几个方法。ExpandoObject 是一个密封类，可以直接使用。

### DynamicObject

考虑一个表示人的对象。通常，您会为名、中间名和姓氏定义属性。现在想象一下在运行时构建该对象的功能，系统事先不知道该对象可能具有哪些属性或可能支持哪些方法。基于 DynamicObject 的对象可以为您提供这种功能。您可能很少需要这种功能，但在此之前，C# 语言无法满足您的需求。

首先，让我们看看 DynamicObject 长什么样：

```
class WroxDynamicObject : DynamicObject
{
    Dictionary<string, object> _dynamicData = new Dictionary<string, object>();

    public override bool TryGetMember(GetMemberBinder binder, out object result)
    {
        bool success = false;
        result = null;
        if (_dynamicData.ContainsKey(binder.Name))
        {
            result = _dynamicData[binder.Name];
            success = true;
        }
        else
        {
            result = "Property Not Found";
            success = false;
        }
        return success;
    }

    public override bool TrySetMember(SetMemberBinder binder, object value)
    {
        _dynamicData[binder.Name] = value;
        return true;
    }

    public override bool TryInvokeMember(InvokeMemberBinder binder,
        object[] args, out object result)
    {
        dynamic method = _dynamicData[binder.Name];
        result = method((DateTime)args[0]);
        return result != null;
    }
}
```

code snippet Dynamic\Program.cs

在此示例中，您重写了三个方法：TrySetMember、TryGetMember 和 TryInvokeMember。

TrySetMember 将新方法、属性或字段添加到对象中。在此示例中，您将成员信息存储在 Dictionary 对象中。传入 TrySetMember 方法的 SetMemberBinder 对象包含 Name 属性，用于标识字典中的元素。

TryGetMember 根据 GetMemberBinder 的 Name 属性从 Dictionary 中检索存储的对象。

那么这些是如何使用的？以下是使用刚创建的新动态对象的代码：

```
dynamic wxDyn = new WroxDynamicObject();
wxDyn.FirstName = "Bugs";
wxDyn.LastName = "Bunny";
Console.WriteLine(wxDyn.GetType());
Console.WriteLine("{0} {1}", wxDyn.FirstName, wxDyn.LastName);
```

看起来很简单，但重写方法的调用在哪里呢？这就是 .NET Framework 提供帮助的地方。DynamicObject 为您处理绑定；您只需像这些属性一直存在一样引用 FirstName 和 LastName 属性即可。

添加方法呢？这也可以轻松完成。您可以使用相同的 WroxDynamicObject 并向其添加 GetTomorrowDate 方法。它接受一个 DateTime 对象，并返回一个表示下一天的日期字符串。代码如下：

```
dynamic wroxDyn = new WroxDynamicObject();
Func<DateTime, string> GetTomorrow = today => today.AddDays(1).ToShortDateString();
wroxDyn.GetTomorrowDate = GetTomorrow;
Console.WriteLine("Tomorrow is {0}", wroxDyn.GetTomorrowDate(DateTime.Now));
```

您使用 Func<DateTime, string> 创建委托 GetTomorrow。该委托表示对 AddDays 的调用。向传入的日期添加一天，并返回该日期的字符串。然后将委托设置为 wroxDyn 对象上的 GetTomorrowDate。最后一行调用新方法，传入今天的日期。

动态魔法再次发生，您得到了一个具有有效方法的对象。

### ExpandoObject

ExpandoObject 的工作方式与上一节中创建的 WroxDynamicObject 类似。区别在于您不需要重写任何方法，如以下代码示例所示：

```
static void DoExpando()
{
    dynamic expObj = new ExpandoObject();
    expObj.FirstName = "Daffy";
    expObj.LastName = "Duck";
    Console.WriteLine("{0} {1}", expObj.FirstName + " " + expObj.LastName);
    Func<DateTime, string> GetTomorrow = today => today.AddDays(1).ToShortDateString();
    expObj.GetTomorrowDate = GetTomorrow;
    Console.WriteLine("Tomorrow is {0}", expObj.GetTomorrowDate(DateTime.Now));
    expObj.Friends = new List<Person>();
    expObj.Friends.Add(new Person() { FirstName = "Bob", LastName = "Jones" });
    expObj.Friends.Add(new Person() { FirstName = "Robert", LastName = "Jones" });
    expObj.Friends.Add(new Person() { FirstName = "Bobby", LastName = "Jones" });
    foreach (Person friend in expObj.Friends)
    {
        Console.WriteLine(friend.FirstName + " " + friend.LastName);
    }
}
```

请注意，此代码与您之前所做的几乎相同。您添加了 FirstName 和 LastName 属性，添加了 GetTomorrow 函数，并做了一件额外的事情——将 Person 对象的集合作为对象的属性添加进去。

乍一看，这似乎与使用 dynamic 类型没有区别。不过，有几个重要的细微差别。首先，您不能只是创建一个空的 dynamic 类型对象。dynamic 类型必须分配给某个值。例如，以下代码无法工作：

```
dynamic dynObj;
dynObj.FirstName = "Joe";
```

如前一示例所示，使用 ExpandoObject 可以实现这一点。

其次，由于 dynamic 类型必须被赋值，如果您调用 GetType，它会报告分配给它的值的类型。因此，如果您分配一个 int，它会报告它是 int。使用 ExpandoObject 或继承自 DynamicObject 的对象则不会发生这种情况。

如果您需要控制动态对象中属性的添加和访问，那么继承自 DynamicObject 是您的最佳选择。使用 DynamicObject，您可以重写多个方法来精确控制对象与运行时的交互方式。对于其他情况，使用 dynamic 类型或 ExpandoObject 可能正是您所需要的。

