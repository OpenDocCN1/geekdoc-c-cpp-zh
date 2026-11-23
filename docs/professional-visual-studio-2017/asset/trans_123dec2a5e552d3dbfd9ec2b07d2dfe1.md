
请参阅图 34-4，查看添加到项目的每个程序集的一系列复选框，其中一个是 Honor Obfuscation Attributes。您可以更改默认行为，使项目中设置的任何排除项优先生效，方法是按程序集取消选中 Honor Obfuscation Attributes 选项。

## ObfuscationAssemblyAttribute

ObfuscationAssemblyAttribute 特性可以应用于程序集，以控制其应被视为类库还是私有程序集。区别在于，对于类库，预期其他程序集将引用其公开的公共类型和方法。因此，混淆工具需要确保这些符号不会被重命名。或者，作为私有程序集，每个符号都可能被重命名。以下是 ObfuscationAssemblyAttribute 的语法：

```
[assembly: ObfuscateAssemblyAttribute(false,
StripAfterObfuscation=true)]
```

### VB

```
<Assembly: ObfuscateAssemblyAttribute(False,
StripAfterObfuscation:=True)>
```

此特性接受的两个参数分别指示它是否为私有程序集，以及是否在混淆后移除该特性。前面的代码片段表明这不是私有程序集，且不应重命名公共符号。此外，该片段表明应在混淆后移除混淆特性——毕竟，对于任何想要反编译程序集的人来说，可用的信息越少越好。将此特性添加到 AssemblyInfo.cs 或 AssemblyInfo.vb 文件中，会自动保留 ObfuscationSample 应用程序中所有公共符号的名称。这意味着您可以移除先前为 GenerateMagicNumber 方法创建的排除项。

## ObfuscationAttribute

ObfuscationAssemblyAttribute 特性的缺点在于，它会公开所有公共类型和方法，无论它们是否仅供内部使用。另一方面，ObfuscationAttribute 特性可以应用于单个类型和方法，因此对混淆内容提供了更精细的控制。为了说明此特性的用法，请重构示例以包含一个名为 EvaluatePerson 的其他公共方法，并将逻辑放入另一个名为 HiddenGenius 的类中：

### C#

```
namespace ObfuscationSample
{
[System.Reflection.ObfuscationAttribute(ApplyToMembers=true,
Exclude=true)]
public class MathematicalGenius
{
public static Int32 GenerateMagicNumber(Int32 age,
Int32 height)
{
return HiddenGenius.GenerateMagicNumber(age,
height);
}
public static Boolean EvaluatePerson(Int32 age, Int32
height)
{
return HiddenGenius.EvaluatePerson(age, height);
}
}

[System.Reflection.ObfuscationAttribute(ApplyToMembers=false,
Exclude=true)]
public class HiddenGenius
{
public static Int32 GenerateMagicNumber(Int32 age,
Int32 height)
{
return (age * height) + DateTime.Now.DayOfYear;
}
}

[System.Reflection.ObfuscationAttribute(Exclude=true)]
public static Boolean EvaluatePerson(Int32 age, Int32
height)
{
   return GenerateMagicNumber(age, height) > 6000;
}
}
```

### VB

```
Namespace ObfuscationSample
<System.Reflection.ObfuscationAttribute(ApplyToMembers:=True, Exclude:=True)>
Public Class MathematicalGenius
Public Shared Function GenerateMagicNumber(ByVal age As Integer, _
ByVal height As Integer) As Integer
Return HiddenGenius.GenerateMagicNumber(age, height)
End Function
Public Shared Function EvaluatePerson(ByVal age As Integer, _
ByVal height As Integer) As Boolean
Return HiddenGenius.EvaluatePerson(age, height)
End Function
End Class
<System.Reflection.ObfuscationAttribute(ApplyToMembers:=False, Exclude:=True)>
Public Class HiddenGenius
Public Shared Function GenerateMagicNumber(ByVal age As Integer, _
ByVal height As Integer) As Integer
Return (age * height) + Today.DayOfWeek
End Function
<System.Reflection.ObfuscationAttribute(Exclude:=True)> _
Public Shared Function EvaluatePerson(ByVal age As Integer, _
ByVal height As Integer) As Boolean
Return GenerateMagicNumber(age, height) > 6000
End Function
End Class
End Namespace
```

在此示例中，`MathematicalGenius` 类是您希望在此库之外公开的类。因此，您希望将此类及其所有方法排除在混淆之外。您可以通过应用 `ObfuscationAttribute` 特性来实现此目的，并将 `Exclude` 和 `ApplyToMembers` 参数均设置为 `True`。

第二个类 `HiddenGenius` 具有混合混淆。由于编写此类的开发人员之间存在一些争议，`EvaluatePerson` 方法需要公开，但此类中的所有其他方法都应被混淆。同样，`ObfuscationAttribute` 特性被应用到该类，以便该类不被混淆。不过，这次您希望默认行为是类中包含的符号被混淆，因此 `ApplyToMembers` 参数设置为 `False`。此外，`Obfuscation` 特性被应用到 `EvaluatePerson` 方法，以便它仍然可访问。

## 注意事项

在几个地方，值得考虑当发生混淆（或者更准确地说，重命名）时会发生什么，以及它如何影响应用程序的运行。

## 反射

.NET Framework 提供了一个丰富的反射模型，通过该模型可以动态查询和实例化类型。不幸的是，某些反射方法对类型和成员名称使用字符串查找。显然，使用重命名混淆会阻止这些查找正常工作，唯一的解决方案是不要混淆任何可能通过反射调用的符号。请注意，控制流混淆没有这种特定的不良副作用。Dotfuscator 的 *智能混淆* 功能会尝试根据应用程序使用反射的方式，自动确定一组有限的符号以排除在重命名之外。例如，假设您使用枚举类型的字段名称。智能混淆可以检测用于检索枚举字段名称的反射调用，然后自动将枚举字段排除在重命名之外。

## 强命名程序集

为程序集指定强名称的目的之一是防止程序集被篡改。不幸的是，混淆依赖于获取现有程序集并在生成新程序集之前修改名称和代码流。这意味着该程序集不再具有有效的强名称。要允许进行混淆，您需要通过在“项目属性”窗口的“签名”选项卡上选中“仅延迟签名”复选框来延迟程序集的签名，如图 34-8 所示。

![](img/4b094f2fedf2a850ca45ab75a3c83389_979_0.png)

### FIGURE 34-8

生成程序集后，您可以按常规方式对其进行混淆。唯一的区别是，混淆后需要对混淆后的程序集进行签名，您可以使用强名称实用工具手动执行此操作，如本示例所示：

```
sn -R ObfuscationSample.exe ObfuscationKey.snk
```

> **注意**
> 
> _强名称实用工具未包含在默认路径中，因此您需要从 Visual Studio 命令提示符（开始 . 所有程序 . Microsoft Visual Studio 2017 . Visual Studio 工具）运行此命令，或输入 sn.exe 的完整路径。_

## 使用延迟签名进行调试

如“项目属性”窗口所示，选中“仅延迟签名”框会阻止应用程序运行或调试。这是因为程序集将无法通过强名称验证过程。要为使用延迟签名的应用程序启用调试，您可以注册相应的程序集以跳过验证。这也使用强名称实用工具完成。例如，以下代码会为 ObfuscationSample.exe 应用程序跳过验证：

```
sn -Vr ObfuscationSample.exe
```

同样，以下代码会重新启用此应用程序的验证：

```
sn -Vu ObfuscationSample.exe
```

每次生成应用程序时都要执行此操作非常麻烦，因此您可以将以下行添加到应用程序的生成后事件中：

```
"$(DevEnvDir)\...\...\Microsoft SDKs\Windows\v7.0A\bin\NETFX 4.0 Tools\sn.exe" -Vr "$(TargetPath)" "$(DevEnvDir)\...\...\Microsoft SDKs\Windows\v7.0A\bin\NETFX 4.0 Tools\sn.exe" -Vr "$(TargetDir) $(TargetName).vshost$(TargetExt)"
```

> **警告**

