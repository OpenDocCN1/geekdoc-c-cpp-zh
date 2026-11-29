

- Assembly 类（用于加载所需的程序集），
- Activator 类（用于创建实际实例），以及最后但同样重要
- Invoke 方法（用于调用所需的方法）。

一个小示例程序展示了操作流程：

一个 Windows Forms 应用程序应动态加载两个程序集（Addieren.dll、Subtrahieren.dll）中的一个，用于计算和或差，生成所包含类的实例，并通过方法调用计算结果。

## 创建类库

首先，我们创建上述两个程序集（选择项目类型“类库”）。分别添加一个类：

```csharp
using System;
using System.Collections.Generic;
using System.Text;

namespace Addieren
{
    public class Compute
    {
        public int Calc(int a, int b)
        {
            return a + b;
        }
    }
}
```

> 注意：Subtrahieren 类的结构同样简单，相关数据可在书籍示例中找到。

编译这两个程序集，稍后将 DLL 复制到实际应用程序的项目目录中。

## 界面

对于我们的调用 Windows Forms 程序，以下简单界面足够了：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_789_0.png)

使用 ComboBox 在运行时选择程序集，单击按钮开始计算。

## 源代码

```csharp
using System.Windows.Forms;
using System.Reflection;
using System.IO;
...
public partial class Form1 : Form
```

加载窗体时，我们首先了解有哪些程序集可用，并将它们的名称添加到 ComboBox 中。这样以后可以随时添加更多库。

```csharp
private void Form1_Load(object sender, EventArgs e)
{
    DirectoryInfo myDir;
    FileInfo[] myFiles;
    myDir = new DirectoryInfo(Application.StartupPath);
    myFiles = myDir.GetFiles("*.dll");
    foreach (FileInfo f in myFiles)
    {
        comboBox1.Items.Add(f.Name.Substring(0, f.Name.Length - 4));
        comboBox1.SelectedIndex = 0;
    }
}
```

单击按钮后，事情就正式开始了：

```csharp
private void button1_Click(object sender, EventArgs e)
{
}
```

从所需程序集加载类型：

```csharp
Type typ = Assembly.LoadFrom(ComboBox1.Text + ".dll").GetType(ComboBox1.Text + ".Compute");
```

创建实例：

```csharp
object obj = Activator.CreateInstance(typ);
```

获取方法（在这里你可以看到反射的优势）：

```csharp
MethodInfo meth = typ.GetMethod("Calc");
```

将输入值转换为整数值：

```csharp
int p1 = Convert.ToInt32(textBox1.Text);
int p2 = Convert.ToInt32(textBox2.Text);
```

调用 Calc 方法并计算返回值：

```csharp
int p3 = (int) meth.Invoke(obj, new object[] { p1, p2 });
label1.Text = "=" + p3.ToString();
}
```

方法调用时的传递值是相关对象以及（在对象数组中）参数/传递值。

> 注意：对象数组中的数量、排列和数据类型必须与要调用方法的参数数量、排列和类型一致！

## 测试

启动程序，选择一个数学函数并单击按钮。label1 中现在应该显示正确的结果。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_790_0.png)

## 备注

如你所见，几乎可以毫无问题地在运行时从外部程序集创建对象并调用其方法。上述源代码可以例如修改为使包含的命名空间也具有相同的名称。在这种情况下，仅在加载时更改程序集名称，即可提供完全不同的功能。这样你可以编程特殊的导入/导出筛选器、加载项等。

## R256 使用 ILSpy 进行“窥探”

在 R248 ... R250 示例中你已经多次熟悉了反射的基础知识，我们不想错过向你介绍 ILSpy 程序的机会，你可以在以下地址下载该程序：http://ilspy.net。该程序大量使用反射的功能，几乎没有任何细节能对它隐藏。

> 注意：此处不再介绍 .NET Reflector，因为它目前仅以付费方式提供。

启动程序，加载一个程序集，或从自动加载的程序集开始。在树形视图中，将向你展示所有包含的类及其成员和属性：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_791_0.png)

如你所见，列出方法内容的高级语言语法（C#、VB.NET）也不是问题。

### 示例：上述代码的 VB 版本

```vb
' Globalisierung2.Form1
Private Function berechneAlter(gebTag As DateTime, heute As
    Dim alter As Integer = heute.Year - gebTag.Year
    Dim gth As DateTime = gebTag.AddYears(alter)
    If gth > heute Then
        alter = alter - 1
    End If
    Return alter
End Function
```

对于极客来说，当然也可以查看 IL（中间语言）代码：

```il
.method private Hidebysig
    Instance int32(int32) berechneAlter (
    valuetype [mscorlib]System.DateTime gebTag,
    valuetype [mscorlib]System.DateTime heute
    ) cil managed
    {
    // Method begins at RVA 0x23660
    // Code size 50 (0x32)
    .maxstack 2
    .locals init (
    [0] int32 alter,
    [1] valuetype [mscorlib]System.DateTime gth,
    [2] valuetype CS$1$0000,
    [3] bool CS$4$00001
    )
    IL_0000: nop
    IL_0001: ldarga.s heute
    IL_0003: call instance int32 [mscorlib]System.DateTime::get_Year()
    IL_0008: ldarga.s gebTag
    IL_000a: call instance int32 [mscorlib]System.DateTime::get_Year()
    IL_000f: sub
    IL_0010: stloc.0
    IL_0011: ldarga.s gebTag
    IL_0013: ldloca.s
    IL_0014: call instance valuetype [mscorlib]System.DateTime [mscorlib]Sy
    IL_0019: stloc.1
    IL_001a: ...
```

> 注意：在许多情况下，显示的语法不能直接编译，但仍然非常有启发性，如本书中的一些示例所示¹。

除了代码之外，直接访问资源也很有趣（参见下图）。

### 字符串表

| 名称 | 值 |
| --- | --- |
| This | AltesBerechnung |
| >>This.Name | Form1 |
| >>This.Type | System.Windows.Forms.Form, System.Windows.Forms, Version=2.0.0.0, C... |
| >>button1.Name | button1 |
| >>button1.Parent | This |
| >>button1.Type | System.Windows.Forms.Button, System.Windows.Forms, Version=2.0.0.0... |
| >>button1.ZOrder | 4 |
| >>button2.Name | button2 |
| >>button2.Parent | This |

### 其他资源

| 名称 | 值（字符串形式） | 类型 |
| --- | --- | --- |
| This.AutoScaleDimensions | (Width=6, Height=13) | System.Drawing.SizeF |
| This.ClientSize | (Width=421, Height=168) | System.Drawing.Size |
| This.imeMode | NoControl | System.Windows.Forms.ImeMode |
| button1.imeMode | NoControl | System.Windows.Forms.ImeMode |
| button1.Location | (X=40, Y=112) | System.Drawing.Point |
| button1.Size | (Width=152, Height=32) | System.Drawing.Size |
| button1.TabIndex | 0 | System.Int32 |

在 WPF 应用程序的情况下，资源也是各个窗口的 XAML 代码，你可以在这里轻松复制：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_793_0.png)

## R257 生成 GUID

对于分布式数据库应用程序，通常需要 GUID 作为唯一 ID。但我们从哪里获取它？

在 .NET 中没问题，随 System 命名空间一起提供的 Guid 类又提供了 NewGuid 方法。

## 示例：显示 GUID

```csharp
...
label1.Text = System.Guid.NewGuid().ToString();
...
```

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_794_0.png)

## R258 将字节转换为兆字节

如果要以兆字节而不是字节显示存储空间大小，必须按以下方式换算：

```csharp
KB = Byte / 1024;
MB = KB / 1024;
GB = MB / 1024;
```

因此适用

```csharp
MB = Byte / 1048576;
```

## 示例：显示当前进程占用的存储空间：

```csharp
...
label1.Text = "Der vom Prozeß belegte Speicherplatz: " +
(Environment.WorkingSet/1048576).ToString("#,##0 MB");
...
```

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_794_1.png)

但请注意以下规则的例外：

> 注意：硬盘制造商以 1,000,000,000 字节表示 GB！

