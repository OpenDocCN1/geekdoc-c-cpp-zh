

起点是回到 ImageRotator 控件的代码中。在注释掉定义自定义事件的那一行后，你将添加以下所有代码来定义一个只读依赖属性：

```vbnet
Public ReadOnly Property ImageURI As String
    Get
        Try
            If Image1 IsNot Nothing AndAlso Image1.Source IsNot Nothing Then
                Return Image1.Source.ToString()
            Else
                Return "No Selection"
            End If
        Catch ex As Exception
            Return ""
        End Try
    End Get
End Property

Private Shared ReadOnly ImageProp As DependencyPropertyKey =
    DependencyProperty.RegisterAttachedReadOnly("ImageURI",
    GetType(String),
    GetType("ProVB_WPF_Step3_ImageRotator"),
    New FrameworkPropertyMetadata(
    "Can you see me now?"))
```

此时，你可能会疑惑为什么要替换更多代码。答案包含两个方面。其一，你正在创建一种可以以声明方式直接在 XAML 中引用的东西。其二，更重要的是，当将此转换为读写属性时，你将能够用双向通信模式取代单向通信（即事件模式），而双向通信模式支持自定义事件提供的同样解耦能力。

目前，你应该先回顾这两个新属性声明中的每一个。从上面来看，第一个看起来应该比较熟悉，因为它是一个标准的类属性定义。目前，此属性映射到 Image 控件中的源属性，但从全局来看，这只是需要公开的属性。正如你很快就会看到的，你可以将其映射到用户控件上的属性，而不是用户控件内部某个控件的属性，这样会更有价值。

接下来是一行标记为 Private 的代码，它定义了一个名为 ImageProp 的 Shared ReadOnly 字段。ImageProp 将是只读属性的名称；由于它是只读的，因此不能创建为真正的依赖属性，而需要创建一个 DependencyPropertyKey。这是依赖属性的只读版本，主要参数是要公开的属性名称及其类型。在此示例中，我们使用 GetType 方法来获取该类型。接下来是提供此属性的对象类型。请注意，我们必须切换到精度较低的 Type.GetType() 方法。请注意，该方法接受一个字符串，且该字符串必须包含对象的完整命名空间。因此，更推荐使用 GetType 方法。

RegisterAttachedReadOnly 方法的最后一个参数是一个 FrameworkPropertyMetadata 对象。该对象的第一个参数是属性的默认值。它包含与设置器应调用位置相关的其他属性，并在属性值更改时为系统定义潜在依赖项。本示例中不需要这些内容。

如果你对新属性不做其他处理，直接跳到主窗口中的映射，那么你可以转到 MainWindow 的设计器并在设计视图中看到此内容。如果你独立操作并遇到问题，这是一个提示；你可以回到此点进行调试。

我说这个是因为在离开此代码之前，下一步是替换之前调用 RaiseEvent 的位置，改为设置你的新依赖属性。你会看到，在代码中每个已注释掉的 RaiseEvent 调用旁边，都有一行新代码，内容如下：

```
SetValue(ImageProp, m_curImagePath)
```

希望此时你会觉得这与自定义事件很相似。当引入新概念（例如 XAML）时，用户通常需要一个熟悉的参考点来构建理解。在这里，你可以看到依赖属性的行为很像自定义属性与自定义事件的结合。

实现此依赖属性的剩余步骤是“监听”更新。当然，在实际的最终 MainWindow.vb 源文件中，事件处理程序已被注释掉。你不是用更多 VB 代码来替换该自定义事件处理程序，而是要修改 XAML。以下是主窗口的 XAML（加粗部分表示将基线 XAML 迁移到步骤 3 版本项目时所做的更改）：

```xml
<Window x:Class="MainWindow"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:my="clr-namespace:Microsoft.Windows.Controls;Name=MainWindow"
    Title="WPF Desktop Application" Height="365" Width="444"
    WindowStyle="None" AllowTransparency="True"
    xmlns:my="clr-namespace:ProVB_WPF_Step3">
    <Grid>
    <Grid.RowDefinitions>
        <RowDefinition Height="25" />
        <RowDefinition Height="215*" />
    </Grid.RowDefinitions>
    <Rectangle Name="TitleBar" HorizontalAlignment="Stretch" Margin="0,0,0,0"
        VerticalAlignment="Top" Fill="Green" VerticalAlignment="Stretch" />
    <Label Grid.Row="0" Height="28" HorizontalAlignment="Left" Margin="10,0,0,0"
        Name="LabelWindowTitle" VerticalAlignment="Top" />
    <Button Height="20" Width="23" HorizontalAlignment="Right" Margin="0,1,1,0"
        Name="ButtonClose" VerticalAlignment="Top" >
        <Image Source="ProVB_WPF_Step3;component/Resources/138_Disable_24x24_72.png"/>
    </Button>
    <Button Height="20" Width="20" HorizontalAlignment="Right" Margin="0,1,25,0"
        Name="ButtonMax" VerticalAlignment="Top" >
        <Image Source="ProVB_WPF_Step3;component/Resources/112_Plus_Green_24x24_72.png"/>
    </Button>
    <Button Height="20" Width="20" HorizontalAlignment="Right" Margin="0,1,47,0"
        Name="ButtonMin" VerticalAlignment="Top" >
        <Image Source="ProVB_WPF_Step3;component/Resources/112_DownArrowShort_Green_24x24_72.png"/>
    </Button>
    <my:Rotator Grid.Row="1" HorizontalAlignment="Center" x:Name="imageRotator1"
        VerticalAlignment="Top" Margin="0,0,0,100" />
    <Thumb Grid.Row="1" Cursor="ScrollAll" Background="(StaticResource ResizeImage)"
        Height="20" Width="20" HorizontalAlignment="Right" Margin="0,0,0,0"
        VerticalAlignment="Bottom" />
    <Label Content="Name:" Grid.Row="1" HorizontalAlignment="Left" Margin="12,0,0,48"
        Name="Label1" Height="28" VerticalAlignment="Bottom" />
    <TextBox Grid.Row="1" Margin="81,0,85,53" Name="TextBox1" Height="23"
        VerticalAlignment="Bottom" />
    <Label Content="Name:" Grid.Row="1" HorizontalAlignment="Left"
        Margin="10,0,0,12" Name="Label2" VerticalAlignment="Bottom" />
    <TextBox Grid.Row="1" Height="23" Margin="81,0,86,17" Name="TextBox2"
        VerticalAlignment="Bottom" />
    </Grid>
</Window>
```

第一处更改添加了一个引用当前项目的新命名空间。.NET 的一个良好集成是能够在 WPF 中引用任何 .NET 命名空间。在此示例中，my 别名被分配给当前项目，并在引用 ImageRotator 控件时在 XAML 中使用。在 XAML 底部附近是新标签和文本框的声明，它们位于窗口底部。

不过，特别值得关注的是第二处高亮代码部分，它描述了新的 Label 控件。请记住，目标是让此标签显示图像的路径，即现在由依赖对象表示的同一路径。要建立此关联，你可以添加类似于在 ImageRotator XAML 中为 ButtonBrowse 所做的 XAML。但这是一个使用替代 XAML 语法进行绑定的机会。

在此示例中，你需要在 <Label> 和 </Label> 标签之间添加以下 XAML：

```xml
<Label Content="
    <Binding ElementName="ImageRotator1" Path="ImageURI" />
</Label.Content>
```

Code snippet from MainWindow.xaml

前面的 XAML 应该看起来很熟悉，因为它与你在 ButtonBrowse 绑定中嵌入的属性相同。不过，在此示例中，你会看到一个非常易读的绑定声明，如果你要绑定多个不同的属性，这种格式可能更易读。不过，此时，你不再需要自定义代码来监听自定义事件，而是直接将标签绑定到控件的 ImageURI 属性。

这只会导致应用程序行为的一个可见变化，并且发生在设计器中。与图 17-13 不同，在图 17-13 中标题栏的标签不可见，一旦你映射了依赖属性，图中显示的默认图像路径就会显示在标题栏上。不过，在运行时，你会看到图 17-14 所示的内容。

在离开本节之前，让我们转到标签控件的属性窗口。既然你已手动添加了此 XAML，就可以使用属性窗口来检查此绑定。WPF 的属性窗口已得到大幅增强，如图 17-15 所示，该图显示了 LabelWindowTitle 控件的 Content 属性。请注意，该属性的绑定定义在属性窗口中得到准确反映，显示源为 ImageRotator1 控件，且 ImageURI 属性是该控件中绑定的路径。

![](img/855329d412afe94041d9d66af91073f1_698_0.png)

