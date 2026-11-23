

世界由众多文化组成，每种文化都有自己的语言以及一套定义好的方式，用于查看和使用数字、使用货币、按字母排序等等。.NET Framework 使用请求评论 1766 标准定义（语言识别标签 — www.ietf.org/rfc/rfc1766.txt）来定义语言和地区，该标准使用由连字符分隔的两个字母代码来指定语言和地区。下表提供了一些文化定义的示例：

| 文化代码 | 说明 |
|---|---|
| en-US | 英语；美国 |
| en-GB | 英语；英国（大不列颠） |
| en-AU | 英语；澳大利亚 |
| en-CA | 英语；加拿大 |
| fr-CA | 法语；加拿大 |

本表中的示例定义了五种不同的文化。这五种文化既有相似之处，也有差异。其中四种文化使用同一种语言（英语），因此在这些文化设置中使用语言代码“en”。语言设置之后是地区设置。尽管这些文化都使用英语，但仍存在差异，因此通过设置地区（例如，US 代表美国，GB 代表英国，AU 代表澳大利亚，CA 代表加拿大）来进一步区分它们非常重要。这些设置反映了这样一个事实：美国使用的英语与英国使用的英语略有不同，等等。除了语言之外，日期和数值的表示方式也存在差异。这就是为什么一种文化的语言和地区是一起表示的。

表中文化之间的差异不仅仅按地区划分。许多国家包含不止一种语言，每种语言可能对日期和其他项目的表示法有自己的偏好。例如，en-CA 指定加拿大的英语使用者。因为加拿大不仅是一个英语国家，还包括面向法语加拿大人的 fr-CA 文化设置。

## 了解文化类型

刚才给出的文化定义称为特定文化定义。此定义尽可能详细，同时定义了语言和地区。另一种文化定义是中性文化定义。每种特定文化都有一个与之关联的指定中性文化。例如，前一张表中显示的英语文化是分开的，但它们也属于一个中性文化：EN（英语）。图 27-1 所示的图表说明了这些文化类型之间的关系。

从该图中可以看出，许多特定文化属于中性文化设置，在层次结构中，中性文化设置高于不变文化；不变文化是一种与文化无关的设置，在网络上传递项目（如日期和数字）时应使用它。执行此类操作时，应使后端数据流不包含用户特定的文化设置。相反，应在应用程序的业务层和表示层中应用这些设置。

![](img/855329d412afe94041d9d66af91073f1_949_0.png)

此外，使用应用程序时请注意中性文化。在大多数情况下，您将构建视图更依赖于中性文化而非特定文化的应用程序。例如，如果您有应用程序的西班牙语版本，您可能会将此版本提供给所有西班牙语使用者，无论他们居住在哪里。在许多应用程序中，西班牙语使用者是来自西班牙、墨西哥还是阿根廷并不重要。在确实有区别的情况下，请使用特定文化设置。

## 查看您的线程

当最终用户请求 ASP.NET 页面或运行 Windows 窗体对话框时，该项目在线程池中的一个线程上执行。该线程关联有一个文化。您可以以编程方式获取有关线程文化的信息，然后检查该文化的特定详细信息。

要查看使用线程并读取该线程文化信息的示例，请从第 1 章中创建的基本 Windows 窗体应用程序开始。要重现此示例，请创建一个名为 ProvB2010_Localization 的新项目，并添加相应的按钮和文本框控件。本章中的代码副本是代码下载的一部分，名为 ProvB2010_Localization。

添加一个名为 DisplayCultureInfo 的新 Sub，并让窗体上测试按钮的 Click 事件处理程序调用它。当触发 TestButton_Click 事件时，将检索用户的文化信息并在 TextBox 控件中显示。新 Sub 的代码如下：

```
Private Sub DisplayCultureInfo()
    Dim ci As New System.Globalization.CultureInfo( _
        System.Threading.Thread.CurrentThread.CurrentCulture.ToString())
    TextBox1.Text = "CURRENT CULTURE'S INFO " & Environment.NewLine
    TextBox1.Text &= "Name: " & ci.Name & Environment.NewLine
    TextBox1.Text &= "Display Name: " & ci.DisplayName & Environment.NewLine
    TextBox1.Text &= "English Name: " & ci.EnglishName & Environment.NewLine
    TextBox1.Text &= "Native Name: " & ci.NativeName & Environment.NewLine
    TextBox1.Text &= "Three Letter ISO Name: " & ci.ThreeLetterISOLanguageName & Environment.NewLine
    TextBox1.Text &= "Calendar Type: " & ci.Calendar.ToString() & Environment.NewLine
End Sub
```

来自 Form1.vb 的代码片段

此简单窗体从 System.Globalization 命名空间创建一个 CultureInfo 对象，并使用 System.Threading.Thread.CurrentThread.CurrentCulture.ToString() 调用分配当前运行线程的文化。一旦 CultureInfo 对象填充了最终用户的文化，就可以使用该文化信息对象提供的各种属性来检索有关该文化的详细信息。运行窗体的示例如图 27-2 所示。

![](img/855329d412afe94041d9d66af91073f1_950_0.png)

图 27-2

请注意，在代码下载中，窗体上有一个附加按钮，这是基于对示例项目所做的其他更改。

CultureInfo 对象包含多个属性，可为您提供特定文化信息。显示的项目仅是该对象可用内容的一小部分。从该图中可以看出，en-US 文化是线程执行的默认设置。除此之外，您还可以使用 CultureInfo 对象获取有关文化的许多其他描述性信息。您始终可以通过 CultureInfo 对象的新实例化提供的重载来更改线程的文化，如下所示：

```
Private Sub DisplayCultureInfo()
    System.Threading.Thread.CurrentCulture =
        New System.Globalization.CultureInfo("th-TH")
    Dim ci As Globalization.CultureInfo =
        System.Threading.Thread.CurrentCulture

    ' Dim ci As New System.Globalization.CultureInfo(
    '     System.Threading.Thread.CurrentThread.CurrentCulture.ToString())
    TextBox1.Text = "CURRENT CULTURE'S INFO" & Environment.NewLine
    TextBox1.Text &= "Name: " & ci.Name & Environment.NewLine
    TextBox1.Text &= "Parent Name: " & ci.Parent.Name & Environment.NewLine
    TextBox1.Text &= "Display Name: " & ci.DisplayName & Environment.NewLine
    TextBox1.Text &= "English Name: " & ci.EnglishName & Environment.NewLine
    TextBox1.Text &= "Native Name: " & ci.NativeName & Environment.NewLine
    TextBox1.Text &= "Three Letter ISO Name: " & _
        ci.ThreeLetterISOLanguageName & Environment.NewLine
    TextBox1.Text &= "Calendar Type: " & ci.Calendar.ToString() & Environment.NewLine
End Sub
```

来自 Form1.vb 的代码片段

在此示例中，只更改了几行代码，以将 CultureInfo 对象的新实例分配给应用程序正在执行的线程的 CurrentCulture 属性。文化设置使 CultureInfo 对象能够定义您要使用的文化。在此示例中，分配了泰国的泰语。TextBox 控件中生成的结果如图 27-3 所示。

![](img/855329d412afe94041d9d66af91073f1_951_0.png)

图 27-3

从该图中可以看出，.NET Framework 提供所使用语言的本机名称，即使它不是基于拉丁字母的样式。在此示例中，结果针对泰国的泰语进行了展示，包括与此文化关联的一些属性（例如，与西欧和美国使用的日历完全不同的日历）。

## 在 ASP.NET 中全局声明文化

ASP.NET 使您能够轻松定义整个 ASP.NET 应用程序或 Web 应用程序中特定页面所使用的文化，这被称为服务器端文化声明。您可以通过相应的配置文件为任何 ASP.NET 应用程序指定文化。要演示此功能，请关闭您最初使用的 ProvB2010_Localization 应用程序，并创建一个名为 ProvB.vb_Russian 的新 ASP.NET 网站。或者，您可以在 Visual Studio 2010 中将此下载文件夹作为网站打开。在 default.aspx 页面上，从工具箱添加一个新的 Calendar 控件，位于文本“欢迎使用 ASP.NET!”之后。

