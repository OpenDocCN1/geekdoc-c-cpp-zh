

## 为 Customers 窗体定义样式

individually for each control, but this approach can become cumbersome and repetitive if your app contains lots of controls. Also, the best apps apply a consistent styling across the UI, and it's difficult to maintain consistency if you have to repeatedly set the same properties and values as you add or change controls. The more times you have to do the same thing, the greater the chances are that you will get it wrong at least once!

为每个控件单独定义样式，但如果应用包含大量控件，这种方法可能会变得繁琐且重复。此外，最好的应用会在整个 UI 中应用一致的样式，如果在添加或更改控件时需要反复设置相同的属性和值，则很难保持一致性。你重复做同一件事的次数越多，至少出错一次的可能性就越大！

With UWP apps, you can define reusable styles. You can implement them as app-wide resources by creating a resource dictionary to make them available to all controls in all pages in an app. You can also define local resources that apply to only a single page in the XAML markup for that page.

对于 UWP 应用，你可以定义可重用的样式。你可以通过创建资源字典将它们实现为应用范围的资源，以便在应用的所有页面中对所有控件可用。你还可以定义仅适用于该页面 XAML 标记中单个页面的本地资源。

In the following exercise, you'll define some simple styles for the Customers app and apply these styles to the Controls form.

在以下练习中，你将为 Customers 应用定义一些简单的样式，并将这些样式应用到 Controls 窗体。

- 1. In Solution Explorer, right-click the Customers project, point to Add, and then select New Item.

- 1. 在“解决方案资源管理器”中，右键单击 Customers 项目，指向“添加”，然后选择“新建项”。

- 2. In the left pane of the Add New Item – Customers dialog, select Visual C#. In the middle pane, select Resource Dictionary. In the Name box, type AppStyles.xaml, and then select Add.

- 2. 在“添加新项 – Customers”对话框的左窗格中，选择 Visual C#。在中间窗格中，选择“资源字典”。在“名称”框中，键入 AppStyles.xaml，然后选择“添加”。

![](img/9e8943a8ec32fe260d556824a524bdf0_700_0.png)

The AppStyles.xaml file appears in the Code and Text Editor window. A resource dictionary is an XAML file that contains resources that the app can use. The AppStyles.xaml file looks like this:

AppStyles.xaml 文件将出现在“代码和文本编辑器”窗口中。资源字典是一个 XAML 文件，包含应用可以使用的资源。AppStyles.xaml 文件如下所示：

```
<ResourceDictionary
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml">
</ResourceDictionary>
```

Styles are one example of a resource, but you can also add other items. In fact, the first resource that you will add is not actually a style but an ImageBrush resource that will be used to paint the background of the outermost Grid control on the Customers form.

样式是资源的一个示例，但你也可以添加其他项。事实上，你将添加的第一个资源实际上不是样式，而是一个 ImageBrush 资源，它将用于绘制 Customers 窗体上最外层 Grid 控件的背景。

- 3. In Solution Explorer, right-click the Customers project, point to Add, and then select New Folder. Then change the name of the new folder to Images.

- 3. 在“解决方案资源管理器”中，右键单击 Customers 项目，指向“添加”，然后选择“新建文件夹”。然后将新文件夹的名称更改为 Images。

- 4. Right-click the Images folder, point to Add, and then select Existing Item.

- 4. 右键单击 Images 文件夹，指向“添加”，然后选择“现有项”。

- 5. In the Add Existing Item – Customers dialog, browse to the \\Microsoft Press\\VCSBS\\ Chapter 25\\Resources folder in your Documents folder, select wood.jpg, and then select Add.

- 5. 在“添加现有项 – Customers”对话框中，浏览到“文档”文件夹中的 \\Microsoft Press\\VCSBS\\ Chapter 25\\Resources 文件夹，选择 wood.jpg，然后选择“添加”。

The wood.jpg file is added to the Images folder in the Customers project. This file contains an image of a tasteful wooden background that you’ll use for the Customers form.

wood.jpg 文件已添加到 Customers 项目的 Images 文件夹中。该文件包含一张雅致的木质背景图像，你将使用它作为 Customers 窗体的背景。

- 6. In the Code and Text Editor window displaying the AppStyles.xaml file, add the following XAML markup shown in bold:

- 6. 在显示 AppStyles.xaml 文件的“代码和文本编辑器”窗口中，添加以下以粗体显示的 XAML 标记：

```
<ResourceDictionary
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml">
    <ImageBrush x:Key="WoodBrush" ImageSource="Images/wood.jpg"/>
</ResourceDictionary>
```

This markup creates an ImageBrush resource called WoodBrush that’s based on the wood.jpg file. You can use this image brush to set the background of a control, and it will display the image in the wood.jpg file.

此标记创建一个名为 WoodBrush 的 ImageBrush 资源，该资源基于 wood.jpg 文件。你可以使用此图像画笔设置控件的背景，它将显示 wood.jpg 文件中的图像。

- 7. Underneath the ImageBrush resource, add the following style shown in bold to the AppStyles.xaml file:

- 7. 在 ImageBrush 资源下方，将以下以粗体显示的样式添加到 AppStyles.xaml 文件中：

```
<ResourceDictionary ...>
    <ImageBrush x:Key="WoodBrush" ImageSource="Images/wood.jpg"/>
    <Style x:Key="PageStyle" TargetType="Page">
        <Setter Property="Background" Value="{StaticResource WoodBrush}"/>
    </Style>
</ResourceDictionary>
```

This markup shows how to define a style. A Style element should have a name (a key that enables it to be referenced elsewhere in the app), and it should specify the type of control that the style can be applied to. You’ll use this style with the Page control.

此标记演示了如何定义样式。Style 元素应有一个名称（一个用于在应用其他位置引用它的键），并且应指定样式可应用到的控件类型。你将使用此样式配合 Page 控件。

The body of a style consists of one or more Setter elements. In this example, the Background property is set to the WoodBrush ImageBrush resource. The syntax is a little curious, though. In a value, you can either reference one of the appropriate system-defined values for the property (such as Red if you want to set the background to a solid red color) or specify a resource that you have defined elsewhere. To reference a resource defined elsewhere, you use the StaticResource keyword and then place the entire expression in curly braces.

样式的主体由一个或多个 Setter 元素组成。在此示例中，Background 属性设置为 WoodBrush ImageBrush 资源。不过，语法有点特别。在值中，你可以引用属性的适当系统定义值之一（例如，如果要将背景设置为纯红色，则为 Red），也可以指定在其他位置定义的资源。要引用在其他位置定义的资源，请使用 StaticResource 关键字，然后将整个表达式放在花括号中。

Before you can use this style, you must update the global resource dictionary for the app in the App.xaml file by adding a reference to the AppStyles.xaml file.

在使用此样式之前，必须通过添加对 AppStyles.xaml 文件的引用来更新 App.xaml 文件中的应用全局资源字典。

- 8. In Solution Explorer, double-click App.xaml to display it in the Code and Text Editor window. The App.xaml file looks like this:

- 8. 在“解决方案资源管理器”中，双击 App.xaml 在“代码和文本编辑器”窗口中显示它。App.xaml 文件如下所示：

```
<Application
    x:Class="Customers.App"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:local="using:Customers">
</Application>
```

Currently, the App.xaml file defines only the app object and brings a few namespaces into scope. The global resource dictionary is empty.

目前，App.xaml 文件仅定义应用对象并将几个命名空间引入作用域。全局资源字典为空。

- 9. Add to the App.xaml file the code shown here in bold:

- 9. 将此处以粗体显示的代码添加到 App.xaml 文件中：

```
<Application
    x:Class="Customers.App"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:local="using:Customers" >

    <Application.Resources>
        <ResourceDictionary>
            <ResourceDictionary.MergedDictionaries>
                <ResourceDictionary Source="AppStyles.xaml"/>
            </ResourceDictionary.MergedDictionaries>
        </ResourceDictionary>
    </Application.Resources>
</Application>
```

This markup adds the resources defined in the AppStyles.xaml file to the list of resources available in the global resource dictionary. These resources are now available for use throughout the app.

此标记将 AppStyles.xaml 文件中定义的资源添加到全局资源字典中可用资源列表中。这些资源现在可在整个应用中使用。

- 10. Switch to the MainPage.xaml file displaying the UI for the Customers form. In the XAML pane, examine the markup for the Page control:

- 10. 切换到显示 Customers 窗体 UI 的 MainPage.xaml 文件。在 XAML 窗格中，检查 Page 控件的标记：

```
<Page
    x:Class="Customers.MainPage"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:lc="using:Customers"
    xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
    xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
    mc:Ignorable="d"
    Background="{ThemeResource ApplicationPageBackgroundThemeBrush}">
```

- 11. In the XAML markup for this control, replace the Background property with a Style property that references the PageStyle style, as shown in bold in the following code:

- 11. 在此控件的 XAML 标记中，将 Background 属性替换为引用 PageStyle 样式的 Style 属性，如以下代码中以粗体显示：

```
<Page
    x:Class="Customers.MainPage"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:lc="using:Customers"
    xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
    xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
    mc:Ignorable="d"
    Style="{StaticResource PageStyle}">
```

- 12. On the Build menu, select Rebuild Solution.

- 12. 在“生成”菜单上，选择“重新生成解决方案”。

The background of the Grid control in the Design View window should switch and display a wooden panel, like this:

“设计视图”窗口中 Grid 控件的背景应切换并显示木质面板，如下所示：

![](img/9e8943a8ec32fe260d556824a524bdf0_703_0.png)

> Note Ideally, you should ensure that any background image that you apply to a page or control maintains its aesthetics as the device form factor and orientation change. An image that looks cool on a 30-inch monitor might appear distorted and squashed on a tablet. It might be necessary to provide alternative backgrounds for different views and orientations and use the Visual State Manager to modify the Background property of a control to switch between them as the visual state changes.

> 注意 理想情况下，你应确保应用到页面或控件的任何背景图像在设备外形规格和方向变化时仍能保持其美观。在 30 英寸显示器上看起来很酷的图像，在平板电脑上可能会显得扭曲和压缩。可能需要为不同的视图和方向提供替代背景，并使用可视状态管理器修改控件的 Background 属性，以便在可视状态更改时在这些背景之间切换。

- 13. Return to AppStyles.xaml in the Code and Text Editor window and add the following FontStyle style after the PageStyle style:

- 13. 返回“代码和文本编辑器”窗口中的 AppStyles.xaml，在 PageStyle 样式之后添加以下 FontStyle 样式：

```
<Style x:Key="PageStyle" TargetType="Page">
    ...
</Style>
<Style x:Key="FontStyle" TargetType="TextBlock">
    <Setter Property="FontFamily" Value="Segoe Print"/>
</Style>
```

This style applies to TextBlock elements and changes the font to Segoe Print. This font resembles a handwriting style.

此样式适用于 TextBlock 元素并将字体更改为 Segoe Print。这种字体类似于手写体。

At this stage, it would be possible to reference the FontStyle style in every TextBlock control that required this font, but this approach wouldn't provide any advantage over simply setting the FontFamily directly in the markup for each control. The real power of styles occurs when you combine multiple properties, as you'll see in the next few steps.

此时，可以在每个需要此字体的 TextBlock 控件中引用 FontStyle 样式，但这种方法并不比直接在每个控件的标记中设置 FontFamily 更具优势。样式的真正威力在于组合多个属性，你将在接下来的几个步骤中看到这一点。

- 14. Add the HeaderStyle style shown here in bold to the AppStyles.xaml file:

- 14. 将此处以粗体显示的 HeaderStyle 样式添加到 AppStyles.xaml 文件中：

```
<Style x:Key="FontStyle" TargetType="TextBlock">
    ...
</Style>
<Style x:Key="HeaderStyle" TargetType="TextBlock" BasedOn="{StaticResource FontStyle}">
    <Setter Property="HorizontalAlignment" Value="Center"/>
    <Setter Property="TextWrapping" Value="Wrap"/>
    <Setter Property="VerticalAlignment" Value="Center"/>
    <Setter Property="Foreground" Value="SteelBlue"/>
</Style>
```

This is a composite style that sets the HorizontalAlignment, TextWrapping, VerticalAlignment, and Foreground properties of a TextBlock object. Additionally, the HeaderStyle style references the FontStyle style by using the BasedOn property. The BasedOn property provides a simple form of inheritance for styles.

这是一个组合样式，用于设置 TextBlock 对象的 HorizontalAlignment、TextWrapping、VerticalAlignment 和 Foreground 属性。此外，HeaderStyle 样式通过使用 BasedOn 属性引用 FontStyle 样式。BasedOn 属性为样式提供了一种简单的继承形式。

You'll use this style to format the labels that appear at the top of the customers TabularView and customers ColumnarView controls. However, these headings have different font sizes (the heading for the tabular layout is bigger than that of the columnar layout), so you'll create two more styles that extend the HeaderStyle style.

你将使用此样式来格式化出现在 customers TabularView 和 customers ColumnarView 控件顶部的标签。但是，这些标题的字体大小不同（表格布局的标题比列式布局的标题大），因此你将创建两个扩展 HeaderStyle 样式的其他样式。

