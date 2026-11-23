

```il
IL_000c: brtrue.s IL_004d
IL_000e: ldc.i4.0
IL_000f: stloc.s V_4
IL_0011: ldloc.s V_4
IL_0013: idiv DecCompile.Program
IL_0019: call class [mscorlib]System.Type [mscorlib]System.Type::GetTypeFromHandle(valuetype [mscorlib]System.RuntimeTypeHandle)
IL_001e: br.s IL_0022
IL_0020: ldc.i4.2
IL_0022: newarr [mscorlib]Microsoft.CSharp.RuntimeBinder.CSharpArgumentInfo
IL_0027: stloc.1
IL_0028: ldc.i4.0
IL_0029: ldc.i4.0
IL_002a: ldc.i4.s 33
IL_002c: ldnull
IL_002d: newobj instance void [Microsoft.CSharp]Microsoft.CSharp.RuntimeBinder.CSharpArgumentInfo::.ctor(valuetype [Microsoft.CSharp]Microsoft.CSharp.RuntimeBinder.CSharpArgumentInfoFlags, string)
IL_0032: stelem.ref
IL_0033: ldc.i4.1
IL_0034: ldc.i4.0
IL_0035: ldnull
IL_0036: newobj instance void [Microsoft.CSharp]Microsoft.CSharp.RuntimeBinder.CSharpArgumentInfo::.ctor(valuetype [Microsoft.CSharp]Microsoft.CSharp.RuntimeBinder.CSharpArgumentInfoFlags, string)
IL_003b: stelem.ref
IL_003c: ldc.i4.2
IL_003d: ldnull
IL_003e: ldtoken (valuetype Microsoft.CSharp.Microsoft.CSharp.RuntimeBinder.CSharpArgumentInfoFlags, string)
IL_0043: newobj instance void [Microsoft.CSharp]Microsoft.CSharp.RuntimeBinder.CSharpArgumentInfo::.ctor(valuetype Microsoft.CSharp.Microsoft.CSharp.RuntimeBinder.CSharpArgumentInfoFlags, string)
IL_0048: stelem.ref
IL_0049: ldloc.1
IL_004a: call class [mscorlib]System.Collections.Generic.IEnumerable`1<class [mscorlib]System.Type>
IL_004f: call class [mscorlib]System.Collections.Generic.IEnumerable`1<class [mscorlib]System.Type> Microsoft.CSharp.RuntimeBinder.CSharpArgumentInfo::<0>o__SiteContainer0`1::<>p__Site1()
IL_0054: stloc.0
IL_0055: ldloc.0
IL_0056: call class [System.Core]System.Runtime.CompilerServices.CallSite`1<class [System.Core]System.Runtime.CompilerServices.CallSiteBinder,class [mscorlib]System.Type,object>>::Create(class [System.Core]System.Runtime.CompilerServices.CallSiteBinder)
IL_005b: ldftn bool DecCompile.Program/'<Main>_SiteContainer0'::'<>p__Site1()
IL_0061: ldnull
IL_0062: newobj instance void class [mscorlib]System.Action`2<class [System.Core]System.Runtime.CompilerServices.CallSite`1<class [System.Core]System.Runtime.CompilerServices.CallSiteBinder>,object>::.ctor(object, native int)
IL_0067: call void [mscorlib]System.Delegate::Combine(System.Delegate, System.Delegate)
IL_006c: castclass [mscorlib]System.Action`2<class [System.Core]System.Runtime.CompilerServices.CallSite`1<class [System.Core]System.Runtime.CompilerServices.CallSiteBinder>,object>
IL_0071: stsfld class [mscorlib]System.Action`2<class [System.Core]System.Runtime.CompilerServices.CallSite`1<class [System.Core]System.Runtime.CompilerServices.CallSiteBinder>,object><class [mscorlib]System.Type, object>::'<>9__CacheSite1'
IL_0076: ldloc.0
IL_0077: ldfld class [mscorlib]System.Type, object>::Target
IL_007c: callvirt instance !1 class [mscorlib]System.Action`2<class [System.Core]System.Runtime.CompilerServices.CallSite`1<class [System.Core]System.Runtime.CompilerServices.CallSiteBinder>,object>::Invoke(class [mscorlib]System.Type, object)
IL_0081: pop
IL_0082: ret
IL_005c: ldtoken [mscorlib]System.Console
IL_0061: call class [mscorlib]System.Type [mscorlib]System.Type::GetTypeFromHandle(valuetype [mscorlib]System.RuntimeTypeHandle)
IL_0066: ldc.i4.0
IL_0067: ldfld object DecCompile.Program/'<>c__DisplayClass1'::'<>9__0'
IL_006c: castclass [mscorlib]System.Action`3<class <Main>c__AnonStorey1, class CompilerServices.CallSite`1<[mscorlib]System.Type,object>::Invoke(0,1,1,2)
IL_0071: nop
IL_0072: call string [mscorlib]System.Console::ReadLine()
IL_0077: ret
IL_0078: ret
} // end of method Program::Main
```

可以肯定地说，C# 编译器为了支持动态类型做了一些额外工作。查看生成的代码，你可以看到对 System.Runtime.CompilerServices.CallSite 和 System.Runtime.CompilerServices.CallSiteBinder 的引用。

CallSite 是一种在运行时处理查找的类型。在运行时对动态对象进行调用时，必须检查该对象以确定成员是否真正存在。此调用站点会缓存这些信息，因此无需重复执行查找。如果没有此过程，循环结构中的性能将值得怀疑。

CallSite 完成成员查找后，会调用 CallSiteBinder。它从调用站点获取信息，并生成一个表示绑定器所绑定操作的表达式树。

这里显然有很多事情在进行。为了优化看起来非常复杂的操作，已经投入了大量精力。显然，虽然使用动态类型可能很有用，但它确实有代价。

## 托管 DLR ScriptRuntime

想象一下，能够向应用程序添加脚本功能，或者在脚本之间传递值，以便应用程序可以利用脚本所做的工作。托管 DLR 的 ScriptRuntime 到你的应用中正是提供此类功能。目前，IronPython、IronRuby 和 JavaScript 受支持作为托管的脚本语言。

ScriptRuntime 使你能够执行代码片段或存储在文件中的完整脚本。你可以选择合适的语言引擎，或允许 DLR 自行确定使用哪个引擎。脚本可以在其自己的应用程序域中创建，也可以在当前应用程序域中创建。你不仅可以在脚本之间传递值，还可以调用在脚本中创建的动态对象上的方法。

这种灵活性为托管 ScriptRuntime 提供了无数用途。以下示例演示了使用 ScriptRuntime 的一种方法。想象一个购物车应用程序。其中一个要求是根据某些标准计算折扣。这些折扣会随着新的销售活动的启动和完成而经常更改。处理此类要求有很多方法；此示例展示了如何使用 ScriptRuntime 和少量 Python 脚本来实现。

为简单起见，该示例是一个 Windows 客户端应用程序。它可以是更大型 Web 应用程序或任何其他应用程序的一部分。图 12-1 显示了该应用程序的示例屏幕。

![](img/9fdff676649c44eb6299d9627f96c2c3_379_0.png)

图 12-1

应用程序使用提供的项目数量和项目总成本值，根据选中的单选按钮应用折扣。在实际应用程序中，系统会使用稍微复杂一些的技术来确定要应用的折扣，但对于此示例，单选按钮足够了。

以下是执行折扣的代码：

```csharp
private void button1_Click(object sender, RoutedEventArgs e)
{
    string scriptToUse;
    if (CostRadioButton.IsChecked.Value)
    {
        scriptToUse = "AmountDisc.py";
    }
    else
    {
        scriptToUse = "CountDisc.py";
    }
    ScriptRuntime scriptRuntime = ScriptRuntime.CreateFromConfiguration();
    ScriptEngine pythonEng = scriptRuntime.GetEngine("Python");
    ScriptSource source = pythonEng.CreateScriptSourceFromFile(scriptToUse);
    ScriptScope scope = pythonEng.CreateScope();
    scope.SetVariable("prodCount", Convert.ToInt32(totalItems.Text));
    scope.SetVariable("amt", Convert.ToDecimal(totalAmt.Text));
    scriptRuntime.Execute(scope);
    label1.Content = scope.GetVariable("retAmt").ToString();
}
```

第一部分只是确定要应用哪个脚本，是 AmountDisc.py 还是 CountDisc.py。AmountDisc.py 根据购买金额进行折扣计算：

```python
discAmt = .25
retAmt = amt
if amt > 25.00:
    retAmt = amt-(amt*discAmt)
```

应用折扣所需的最低金额为 25 美元。如果金额低于该数额，则不应用折扣；否则，应用 2.5% 的折扣。

CountDisc.py 根据购买的项目数量应用折扣：

```python
discCount = 5
discAmt = .1
retAmt = amt
if prodCount > discCount:
    retAmt = amt-(amt*discCount)
```

在此 Python 脚本中，购买的项目数量必须超过 5 才能对总成本应用 10% 的折扣。

下一步是设置 ScriptRuntime 环境。为此，将执行四项特定任务：创建 ScriptRuntime 对象、设置合适的 ScriptEngine、创建 ScriptSource 和创建 ScriptScope。

ScriptRuntime 对象是托管的起点或基础。它包含托管环境的全局状态。ScriptRuntime 是使用 CreateFromConfiguration 静态方法创建的。app.config 文件如下所示：

```xml
<configuration>
<configSections>
<section
```

