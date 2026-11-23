

```vb
Dim pwd As String = Password.Get(context)

Dim inBuffer As Byte()
Dim outBuffer As Byte()

'the key is the input to the encryptor
'we can only decrypt using the same password
aes.Key = hash.ComputeHash(System.Text.Encoding.ASCII.GetBytes(pwd))
'Electronic Codebook format (each block is encrypted individually)
aes.Mode = CipherMode.ECB

Dim encryptor As ICryptoTransform = aes.CreateEncryptor()
inBuffer = Encoding.ASCII.GetBytes(plaintext)

'here's the actual encryption
outBuffer = encryptor.TransformFinalBlock(inBuffer,
    0, inBuffer.Length)

'store the output in the current workflow context
'Base64 to avoid any high ASCII issues
Output.Set(context, Convert.ToBase64String(outBuffer))
End Sub
End Class
```

### 来自 CustomActivity 的代码片段

加密使用 AES 加密，尽管你可以使用 System.Security.Cryptography 命名空间中的任何加密方法。你可以查看第 34 章以了解有关此命名空间中类的更多详细信息，但使用它们的机制如下：

- 1. 创建一个加密服务提供程序的实例。
- 2. 在服务提供程序上设置 Key（以及可选的 IV，即初始化向量）属性。这是用于提供加密的值（即密码）。
- 3. 使用服务提供程序创建实际的加密器。
- 4. 加密文本。请注意，加密方法（TransformFinalBlock）不接受字符串，而是接受字节数组，因此需要将输入（和输出）转换。

将另一个类 (DecryptActivity) 添加到项目中。DecryptActivity 的代码基本上是 EncryptActivity 的镜像：

```vb
Imports System.Activities
Imports System.Security
Imports System.Security.Cryptography
Imports System.Text

Public Class DecryptActivity
    Inherits CodeActivity

    Public Property Input As InArgument(Of String)
    Public Property Password As InArgument(Of String)
    Public Property Output As OutArgument(Of String)

    Protected Overrides Sub Execute(ByVal context As CodeActivityContext)
        Dim aes As New AesCryptoServiceProvider
        Dim hash As New MD5CryptoServiceProvider

        'convert the input parameters from the current context
        Dim encryptedtext As String = Input.Get(context)
        Dim pwd As String = Password.Get(context)

        Dim inBuffer As Byte()
        Dim outBuffer As Byte()

        'generate security hash from the password
        aes.Key = hash.ComputeHash(Encoding.ASCII.GetBytes(pwd))
        aes.Mode = CipherMode.CBC

        'create decryptor
        Dim decryptor As ICryptoTransform = aes.CreateDecryptor()
        Dim inBuffer = Convert.FromBase64String(encryptedText)

        'do actual decryption
        outBuffer = decryptor.TransformFinalBlock(inBuffer, 0, inBuffer.Length)

        'Save the decrypted text to the current workflow context
        Output.Set(context, Encoding.ASCII.GetString(outBuffer))

    End Sub

End Class
```

两个活动的主要区别在于，你不是创建加密器，而是创建解密器。此外，因为加密器的输出已转换为 base 64 字符串，所以使用 FromBase64String 将其转换为字节数组。

![](img/855329d412afe94041d9d66af91073f1_941_0.png)

新活动在编译之前不会出现在工具箱中，因此请生成项目以确保一切正常。完成此操作后，你可以生成工作流来测试这两个活动。切换到工作流设计器。你应该在工具箱中看到新活动（参见图 26-18）。

将 Sequence 活动拖到设计器上，然后向其中添加 EncryptActivity、DecryptActivity 和 WriteLine 活动。最终工作流应如图 26-19 所示。

![](img/855329d412afe94041d9d66af91073f1_941_1.png)

输入参数将由宿主控制台应用程序提供。为此，你需要使用所需参数配置工作流。然后通过包含包含这些参数的 Dictionary 将它们提供给工作流。单击工作流设计器上的 Arguments 链接。你将使用两个输入参数（用于要加密的文本和密码）和一个输出参数（用于解密后的文本）。这些参数的名称不需要与自定义活动的属性匹配，但在 Dictionary 中区分大小写，因此你需要确保它们被正确添加（参见图 26-20）。

| 名称 | 方向 | 参数类型 | 默认值 |
|---|---|---|---|
| inputText | In | String | 颜色一个 10 表达式 |
| inputPassword | In | String | 输入一个 10 表达式 |
| outputText | Out | String | 不支持默认值 |
| 创建参数 | | | |

图 26-20

同样，你需要一个变量来保存加密后的临时值，因此请使用设计器的 Variables 窗格添加一个新变量。名称不重要，但应为 String。在下表中，此变量名为 tempText。

现在你可以设置活动的属性了。下表显示了它们应如何设置：

| 活动 | 属性 | 值 |
| :--- | :--- | :--- |
| EncryptActivity | Input | inputText |
| | Password | password |
| | Output | tempText |
| DecryptActivity | Input | tempText |
| | Password | password |
| | Output | outputText |
| WriteLine | Text | String |
| | | String.Format("*{0} encrypted is {1} and decrypted is {2}", inputText, tempText, outputText) |

你现在可以将注意力转向将调用工作流的主例程。传递给工作流的输入和 Invoke 方法的输出均为 Dictionary(Of String, Object) 类型。你用于将项添加到 Dictionary 的键很重要，因为它应与你添加到工作流的参数名称匹配，包括名称的大小写。以下代码显示控制台应用程序的 Main 方法：

```vb
Shared Sub Main()
    Dim params As New Dictionary(Of String, Object)
    Dim output As New Dictionary(Of String, Object)

    'add the input parameters
    params.Add("inputText", "Some text to encrypt")
    params.Add("password", "Supr35cr3t!")

    Console.WriteLine("The original text is: {0}",
    params.Item("inputText").ToString())

    output = WorkflowInvoker.Invoke(params)
    Console.WriteLine("The decrypted string is: {0}",
    output.Item("outputText").ToString())

    Console.WriteLine("Press ENTER to exit")
    Console.ReadLine()
End Sub
```

你可以为输入和输出重用同一个 Dictionary，但在此示例中创建了两个字典以避免任何混淆。两个输入参数被添加到输入字典中，请记住区分大小写，并且应与你之前在工作流中创建的参数匹配。此输入字典作为参数添加到对 WorkflowInvoker.Invoke 的调用中。这还会用工作流的任何输出参数填充输出字典——在此示例中为 outputText。运行此工作流应显示相同的输入和输出文本。

## 动态加载工作流

由于每个工作流都是一个自包含的 XAML 块，你可能希望动态加载工作流，而不是将其编译到应用程序中。这使你能够通过创建或编辑 XAML 并使其可供应用程序使用，更轻松地更改或扩展应用程序。

为了在编译时让 XAML 文件保持“松散”状态，你需要更改 XAML 文件的属性。在解决方案资源管理器中选择工作流文件，并将生成操作设置为 Content，将复制到输出目录设置为 如果较新则复制。生成应用程序时，这将把 XAML 文件移动到输出目录。DynamicallyLoadingWorkflows 示例包含三个示例工作流。

要加载其中一个工作流，你使用 ActivityXamlServices.Load 方法。这来自 System.Activities.XamlIntegration 命名空间。该方法接受 XAML 文件的路径并加载它。然后可以将其传递给 WorkflowInvoker 以正常执行：

```vb
Shared Sub Main()
    'load a workflow
    ' in this case based on the current tick
    ' of the clock
    Dim tickCount As Integer = 2
    Dim pick As Integer = DateTime.Now.Second Mod 3
    Dim filename As String =
        String.Format("Workflow{0}.xaml", pick + 1)
    WorkflowInvoker.Invoke(ActivityXamlServices.Load(filename))
    Console.WriteLine("Press ENTER to exit")
    Console.ReadLine()
End Sub
```

前面的代码期望在可执行文件所在的同一目录中有三个 XAML 文件。它随机选择其中一个，使用 ActivityXamlServices.Load 加载它，并执行它。你可以多次运行以确认它选择了不同的工作流。

虽然这是动态加载工作流的一个简单示例，但在构建工作流应用程序时，该方法可能非常有用。例如，你可能有基于客户类型或产品的单独工作流。你可以使用此方法根据需要从工作流库中加载正确的工作流。此外，随着需求的变化，你可以更新 XAML 文件，而无需更新应用程序以反映更改。

## 重新托管工作流设计器

使用工作流时的一个常见请求是使用户能够创建和编辑自己的工作流。在过去，这一直很棘手，因为你随后必须使用 WPF 重新创建功能，或者弄清楚使其工作所需的接口。然而，使用此版本的 WF，这变得容易多了。

你可以通过创建 WorkflowDesigner 类的新实例并将 View 属性插入到宿主的位置，在任何 WPF 应用程序中托管工作流设计器界面。WorkflowDesigner 类还包含可通过 PropertyInspectorView 属性提供给应用程序的标准属性网格。

创建一个新的 WPF 应用程序来托管工作流设计器。应用程序的主窗口将托管一组可用控件，以及工作流设计器和属性窗口。以下代码显示应用程序的 XAML：

```xml
<Window x:Class="MainWindow"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:sys="clr-namespace:System;assembly=mscorlib"
    xmlns:act="clr-namespace:System.Activities;assembly=System.Activities"
    xmlns:toolbox="clr-namespace:System.Activities.Presentation.Toolbox;
    assembly=System.Activities.Presentation"
    Title="Rehosting Workflow Designer" Height="500" Width="700" >
    <Window.Resources>
```

