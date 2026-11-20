

t.GetMethods()。对于每个方法，我们需要查找其属性。因此，我们使用 object[] attributes，并使用 method.GetCustomAttributes(true) 为 object[] 数组赋值。提醒一下，true 用于告诉函数我们想要包含 BaseClass 可能继承的父类。

现在我们有了每个方法的属性数组，需要查看每个属性。

```
foreach(object o in baseClasses)
{
    Type t = o.GetType();
    MethodInfo[] methods = t.GetMethods();
    foreach(MethodInfo method in methods)
    {
        object[] attributes = method.GetCustomAttributes(true);
        foreach(object attribute in attributes)
        {
            if (attribute is MyAttribute)
            {
            }
        }
    }
}
```

一旦我们有了一个属性，就应该检查它是否是我们期望的 MyAttribute 属性。如果是，那么我们可以检查该属性的名称是什么。

```
foreach(object o in baseClasses)
{
    Type t = o.GetType();
    MethodInfo[] methods = t.GetMethods();
    foreach(MethodInfo method in methods)
    {
        object[] attributes = method.GetCustomAttributes(true);
        foreach(object attribute in attributes)
        {
            if (attribute is MyAttribute)
            {
                MyAttribute ma = attribute as MyAttribute;
                if(ma.Name == "Update")
                {
                }
            }
        }
    }
}
```

因此，我们将 MyAttribute ma 赋值给 attribute 作为 MyAttribute。我们知道这有效，因为 attribute 是 MyAttribute。然后我们可以检查其名称是否为 "Update"，如果是，那么我们将开始查看的方法添加到事件中。下面是最终算法：

```
foreach(object o in baseClasses)
{
    Type t = o.GetType();
    MethodInfo[] methods = t.GetMethods();
    foreach(MethodInfo method in methods)
    {
        object[] attributes = method.GetCustomAttributes(true);
        foreach(object attribute in attributes)
        {
            if (attribute is MyAttribute)
            {
                MyAttribute ma = attribute as MyAttribute;
                if (ma.Name == "Update")
                {
                    EventInfo ei = typeof(SpecialAttributes).GetEvent("UpdateEvent");
                    Type t = ei.EventHandlerType;
                    Delegate d = Delegate.CreateDelegate(t, o, method);
                    ei.AddEventHandler(this, d);
                }
            }
        }
    }
}
```

这需要几个步骤。首先，我们需要获取要分配给它的事件的 EventInfo。因此，在 SpecialAttributes 中，我们将 EventInfo ei 赋值为 typeof(SpecialAttributes).GetEvent("UpdateEvent") 的返回值。然后，我们需要从中获取类型。这是通过 Type t = ei.EventHandlerType 完成的，其中 EventHandlerType 是 UpdateEvent 所分配的 UpdateHandler。

在正确类型的对象中找到的每个函数都会使用 Delegate d = Delegate.CreateDelegate() 分配一个新的委托。Delegate 的 CreateDelegate() 函数接受三个参数：第一个是它要为其创建委托的类型，在此例中为 Type t；然后它想知道拥有我们要分配给该事件的函数的是什么，在此例中为 object o；最后，我们需要知道分配给该事件的函数是什么，即我们扫描的 MethodInfo method 属性的函数。

然后，我们使用 AddEventHandler() 将 Delegate d 分配给从 SpecialAttributes 类获得的 EventInfo ei。语句中的第一个参数是事件分配给的对象，我们使用 this 关键字将类本身作为对象。分配给该对象的回调是 Delegate d。

现在，当游戏运行时，会创建对象。对象创建后，会扫描具有属性的函数。如果属性的名称是 "Update"，则该函数会被分配给 UpdateEvent，即调用 MonoBehaviour 的 Update() 函数。

这种实用程序允许以大量简单的方式连接类。更好的对象间通信使您的代码能够更智能、更聪明地工作。当然，这取决于您对 Reflection 的可能性以及如何使用 Attributes 来增强 Reflection 能力的理解程度。

这里所示的示例不是操作场景的最佳方式。这是一种蛮力方式，用于确保场景中的对象将其 OnUpdate() 函数添加到由 MonoBehaviour 处理的单个 Update() 中。当然，更简单的方法是使用 EventHandler += object.OnUpdate()，但这可能并不总是可行。在您根本无法在对象之前创建场景管理器的情况下，类似这样的方法可能更有用。

### 8.11.7 属性标志

属性可以应用于类、函数和变量。我们还应该考虑跟踪属性应应用于什么，限制属性可以使用的位置，以防止属性被应用到您不希望分配特定属性的对象上。

在声明新属性类时，我们有几个可应用的选项。

```
[AttributeUsage(AttributeTargets.Method)]
public class MyOtherAttribute : Attribute
{
}
```

上述代码使 MyOtherAttribute 仅适用于您的类函数。我们还可以使用按位运算符 | 添加其他 AttributeTargets 以添加多个标志。此类标志在第 8.9 节中已介绍。

```
[AttributeUsage(AttributeTargets.Method | AttributeTargets.Field)]
public class MyOtherAttribute : Attribute
{
}
```

这将选项更改为同时包含函数和变量。正如我们刚才在第 8.9.3 节中看到的按位运算符 |，我们知道 AttributeTargets 枚举是为按位检查设置的。

### 8.11.8 我们学到了什么

本章末尾的特殊属性练习会将每个类成员打印到 Console 面板。函数的输出描述了每个成员及其自定义属性。使用自定义属性，我们可以将其用于帮助完成许多不同的任务。带有时间延迟的 Update 属性 [UpdateAttribute(3.0f)] 可以指示函数是否应添加到更新事件以及应以何频率更新。

每个怪物都可以拥有具有不同时间值的不同版本的 UpdateAttribute。更聪明、更快的怪物可以比更新间隔有较长延迟的更慢、更愚蠢的怪物更新得更频繁。如果您复活一个角色，各种属性可能需要重置为默认值。如果每个不同的角色都有不同的属性集，记账可能会变得更加困难。一个 [RestoreAttribute(int restoredAmount)] 属性将使记账自动化。只需获取所有需要恢复的字段并将它们恢复到指示的恢复量即可。

使用自定义属性提供了一个易于读取的系统，用于将重要信息附加到函数或变量。

## 8.12 架构与组织

迄今为止，本书主要关注编写单个类或将一个类继承到另一个类。这对于学习语言机制没问题，但对构建更大的项目没有帮助。花点时间退后一步，思考一下所有类如何组合在一起以构建整个项目。这需要完全不同的思维方式。

在为游戏构建结构时，按任务保持 C# 文件分开很重要。当任务分离到不同文件中时，可以根据需要更轻松地添加或合并任务。保持的分离越多，在工程师团队工作时，文件需要合并的频率就越低。

如果每个类的范围仅限于几个相关任务，您也会减少需要查找以修复错误的位置数量。这在使用调试器时也有帮助；如果文件不长且范围有限，您只需在较小的文件中找到问题并修复它即可。

当独自工作时，很容易对代码库拥有所有权。您知道所有东西在哪里，并且更清楚它在做什么。但是，在团队合作时，每个人都需要专注于代码库中较小、更专业的部分。当您能够专注于特定任务时，您就能更好地限制范围并构建更精心设计的类。

一旦每个任务都有自己的文件，在您处理它时，不太可能有太多人需要触碰该文件。这减少了在使用 Git 或 Subversion (SVN) 等版本控制系统时需要进行的合并次数。如果单个 C# 脚本文件跨越许多不同的操作，那么越来越多的人需要对文件进行更改。当您检入文件时，如果合并不正确，将您的更改与许多其他更改合并可能会造成问题。

以构建复杂游戏为目的来处理项目需要大量思考；幸运的是，如果您编写的函数几乎没有或没有副作用，那么您就能更轻松地将类和函数重新排列和分离到不同的文件中。

