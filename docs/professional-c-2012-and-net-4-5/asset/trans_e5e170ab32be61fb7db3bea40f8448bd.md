
数字格式字符串 ###,###,###,###，其中 # 表示数字，"," 是分组分隔符（代码文件 BookOfTheDay/BookOfTheDayForm.cs）：

```csharp
public void SetDateAndNumber()
{
    DateTime today = DateTime.Today;
    textDate.Text = today.ToString("D");
    int itemsSold = 327444;
    textItemsSold.Text = itemsSold.ToString("###,###,###,###");
}
```

在 BookOfTheDayForm 类的构造函数中，会调用 WelcomeMessage 和 SetDateAndNumber 方法：

```csharp
public BookOfTheDayForm()
{
    WelcomeMessage();
    InitializeComponent();
    SetDateAndNumber();
}
```

当将窗体的 Localizable 属性从 false 重置为 true 时，Windows 窗体设计器的一个神奇功能将启动。这会为对话框创建一个基于 XML 的资源文件，用于存储所有资源字符串和属性（包括 Windows 窗体元素的位置和大小、嵌入图片等）。此外，InitializeComponent 方法的实现也会发生变化；会创建 System.Resources.ResourceManager 类的一个实例，并且使用 GetObject 方法来获取文本字段和图片的值和位置，而不是将值直接写入代码中。GetObject 使用当前线程的 CurrentUICulture 属性来查找资源的正确本地化。

以下是文件 BookOfTheDayForm.Designer.cs 中 InitializeComponent 的一部分，在将 Localizable 属性设置为 true 之前，此处设置了 textBoxTitle 的所有属性：

```csharp
private void InitializeComponent()
{
    //...
    // this.textTitle = new System.Windows.Forms.TextBox();
    // ...
    // textTitle
    // ...
    this.textTitle.Anchor = ((System.Windows.Forms.AnchorStyles)
        ((System.Windows.Forms.AnchorStyles.Top |
        System.Windows.Forms.AnchorStyles.Left |
        System.Windows.Forms.AnchorStyles.Right)));
    this.textTitle.Location = new System.Drawing.Point(29, 164);
    this.textTitle.Name = "textTitle";
    this.textTitle.Size = new System.Drawing.Size(231, 20);
    this.textTitle.TabIndex = 3;
}
```

通过将 Localizable 属性设置为 true，InitializeComponent 方法的代码会自动更改：

```csharp
private void InitializeComponent()
{
    System.ComponentModel.ComponentResourceManager resources =
        new System.ComponentModel.ComponentResourceManager(
        typeof(BookOfTheDayForm));
    //...
    this.textTitle = new System.Windows.Forms.TextBox();
    //
    // textTitle
    //
    resources.ApplyResources(this.textTitle, "textTitle");
    this.textTitle.Name = "textTitle";
}
```

资源管理器从哪里获取数据？当将 Localizable 属性设置为 true 时，将生成资源文件 BookOfTheDay.resx。在此文件中，可以找到 XML 资源的架构，后面跟着窗体中的所有元素：Type、Text、Location、TabIndex 等等。

类 ComponentResourceManager 派生自 ResourceManager，并提供 ApplyResources 方法。使用 ApplyResources 时，用第二个参数定义的资源将应用到第一个参数中的对象。

以下 XML 片段显示了 textBox1 的几个属性：Location 属性的值为 29, 164；Size 属性的值为 231, 20；Text 属性设置为 Professional C# 2012；等等。对于每个值，还会存储值的类型。例如，Location 属性的类型为 System.Drawing.Point，该类可以在程序集 System.Drawing 中找到。

为什么位置和大小存储在此 XML 文件中？在进行翻译时，许多字符串的大小会完全不同，不再适合原始位置。当位置和大小全部存储在资源文件中时，本地化所需的所有内容都存储在此文件中，与 C# 代码分开（代码文件 BookOfTheDay/BookOfTheDay.Form.resx）：

```xml
<data name="textTitle.Anchor" type="System.Windows.Forms.AnchorStyles, System.Windows.Forms">
    <value>Top, Left, Right</value>
</data>
<data name="textTitle.Location" type="System.Drawing.Point, System.Drawing">
    <value>29, 164</value>
</data>
<data name="textTitle.Size" type="System.Drawing.Size, System.Drawing">
    <value>231, 20</value>
</data>
<data name="textTitle.TabIndex" type="System.Int32, mscorlib">
    <value>3</value>
</data>
<data name="textTitle.Text" xml:space="preserve">
    <value>Professional C# 2012</value>
</data>
<data name=">>textTitle.Name" xml:space="preserve">
    <value>textTitle</value>
</data>
<data name=">>textTitle.Type" xml:space="preserve">
    <value>System.Windows.Forms.TextBox, System.Windows.Forms, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089</value>
</data>
<data name=">>textTitle.Parent" xml:space="preserve">
    <value>This</value>
</data>
<data name=">>textTitle.ZOrder" xml:space="preserve">
    <value>2</value>
</data>
```

更改某些资源值时，无需直接处理 XML 代码。您可以直接在 Visual Studio 设计器中更改这些资源。每当更改窗体的 Language 属性和某些窗体元素的属性时，都会为指定语言生成一个新资源文件。通过将 Language 属性设置为 German 来创建窗体的德语版本，通过将其设置为 French 来创建法语版本，以此类推。对于每种语言，您都会得到一个带有更改属性的资源文件：在此示例中，即 BookOfTheDay.Form.de.resx 和 BookOfTheDay.Form.fr.resx。

下表显示了德语版本所需的更改：

| 德语名称 | 值 |
| :--- | :--- |
| $this.Text (窗体标题) | Buch des Tages |
| labelItemsSold.Text | Bücher verkauft: |
| labelBookOfTheDay.Text | Buch des Tages: |

下表显示了法语版本的更改：

| 法语名称 | 值 |
| :--- | :--- |
| $this.Text (窗体标题) | Le livre du jour |
| labelItemsSold.Text | Des livres vendus: |
| labelBookOfTheDay.Text | Le livre du jour: |

默认情况下，图像不会移动到卫星程序集。但是，在示例应用程序中，旗帜应根据国家而变化。要实现此目的，您需要将美国国旗图像添加到文件 Resources.resx 中。您可以在 Visual Studio 解决方案资源管理器的 Properties 部分中找到此文件。使用资源编辑器，选择 Images 类别，如图 28-10 所示，并添加文件 americanflag.bmp。要使图像本地化成为可能，图像在所有语言中必须具有相同的名称。在此示例中，文件 Resources.resx 中的图像名称为“Flag”。您可以在属性编辑器中重命名图像。在属性编辑器中，您还可以指定是否应将图像复制到输出目录。

### 图 28-10

![](img/9fdff676649c44eb6299d9627f96c2c3_886_0.png)

对于链接图像，图像文件必须随应用程序一起交付。如果要将图像嵌入程序集中，可以将 Persistence 属性更改为 Embedded。

您可以通过将文件 Resources.resx 复制到 Resources.de.resx 和 Resources.fr.resx，并将旗帜替换为 GermanFlag.bmp 和 FranceFlag.bmp 来添加旗帜的本地化版本。因为仅在中性资源中才需要强类型资源类，所以可以清除所有特定语言资源文件的 CustomTool 属性。

现在编译项目会为每种语言创建一个卫星程序集。在调试目录（或发布目录，具体取决于您的活动配置）中，会创建 de 和 fr 等语言子目录。在这样的子目录中，您会找到文件 BookOfTheDay.resources.dll。这样的文件是仅包含本地化资源的卫星程序集。使用 ildasm 打开此程序集时，您将看到带有嵌入资源和定义的区域设置的清单。例如，程序集在程序集属性中具有区域设置 de，因此可以在 de 子目录中找到它。您还可以使用 .mresource 看到资源的名称；它以前缀命名空间 Wrox.ProCSharp.Localization 开头，后跟类名 BookOfTheDayForm 和语言代码 de。

## 以编程方式更改区域性

在翻译资源并生成卫星程序集后，您将根据为用户配置的区域性获得正确的翻译。此时尚未翻译欢迎消息。这需要以不同的方式完成，如您稍后将看到。
