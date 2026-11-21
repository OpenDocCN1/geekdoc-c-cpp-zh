

请注意，MenuItem 元素作为 Menu 控件的子项出现。如果您愿意，可以直接在 XAML 窗格中键入代码来创建菜单项，而无需使用集合编辑器对话框。

- 10. 在“调试”菜单上，单击“启动但不调试”以生成并运行应用程序。

当窗体出现时，您应该能在窗口顶部标题栏下方看到菜单。按 Alt 键；菜单应获得焦点，“File”中的“F”和“Help”中的“H”都应带有下划线，如下所示：

![](img/d9ef2aad03011fc9c19e1bfdac39751d_511_0.png)

如果您单击其中任何一个菜单项，目前不会发生任何事情，因为您尚未定义这些项将包含的子菜单。

- 11. 关闭窗体，并返回到 Visual Studio 2010。

- 12. 在 XAML 窗格中，修改 _File 菜单项的定义，从标记末尾删除“/”字符，并按此处所示的粗体添加子菜单项以及闭合 </MenuItem> 元素：

```xml
<MenuItem Header="_File" >
    <MenuItem Header="New Member" Name="newMember" />
    <MenuItem Header="Save Member Details" Name="saveMember" />
    <Separator/>
    <MenuItem Header="E_xit" Name="exit" />
</MenuItem>
```

此 XAML 代码将“新建成员”、“保存成员详细信息”和“退出”作为命令添加到“文件”菜单。<Separator/> 元素在显示菜单时显示为一条栏，通常用于对相关菜单项进行分组。除了分隔符之外，每个菜单项还被赋予一个名称，因为您将在稍后的应用程序中需要引用它们。

提示 您也可以通过使用“集合编辑器：项”对话框向 MenuItem 元素添加子菜单项。与 Menu 控件类似，每个 MenuItem 元素都有一个名为 Items 的属性，它是 MenuItem 元素的集合。您可以单击 MenuItem 元素的“属性”窗格中 Items 属性出现的省略号按钮，以打开另一个“集合编辑器：项”对话框实例。您添加的任何项都将显示为 MenuItem 元素的子项。

- 13. 修改 _Help 菜单项的定义，并按此处所示的粗体添加子菜单项：

```xml
<MenuItem Header="_Help" >
    <MenuItem Header="About Middleshire Bell Ringers" Name="about" />
</MenuItem>
```

- 14. 在“调试”菜单上，单击“启动但不调试”以生成并运行应用程序。当窗体出现时，单击“文件”菜单。您应该能看到子菜单项，如下所示：

![](img/d9ef2aad03011fc9c19e1bfdac39751d_512_0.png)

您也可以单击“帮助”菜单以显示“关于米德尔夏尔敲钟者”子菜单项。不过，单击子菜单项时它们都不会执行任何操作。您将在下一节中了解如何将菜单项与操作关联。

- 15. 关闭窗体，并返回到 Visual Studio 2010。

- 16. 在“解决方案资源管理器”中，右键单击 BellRingers 项目，指向“添加”，然后单击“现有项”。在“添加现有项 – BellRingers”对话框中，转到文档文件夹下的 Microsoft Press\Visual CSharp Step by Step (Chapter 23 文件夹。在“文件名”文本框旁边的下拉列表框中，选择“所有文件 (*.*)”。选择 Face.bmp、Note.bmp 和 Ring.bmp 文件，然后单击“添加”。

此操作将三个图像文件作为资源添加到您的应用程序中。

- 17. 在 XAML 窗格中，修改 newMember、saveMember 和 about 菜单项的定义，并添加 MenuItem.Icon 子元素，引用您在上一步中添加到项目的三个图标文件，如下一处所示的粗体。请注意，您还需要从每个 MenuItem 元素的闭合标记中删除“/”字符，并添加 </MenuItem> 标记：

```xml
<Menu Height="22" Name="menu1" ... >
<MenuItem Header="_File" >
<MenuItem Header="_New Member" Name="newMember" >
<MenuItem.Icon>
<Image Source="Face.bmp"/>
</MenuItem.Icon>
</MenuItem>
<MenuItem Header="_Save Member Details" Name="saveMember" >
<MenuItem.Icon>
<Image Source="Note.bmp"/>
</MenuItem.Icon>
</MenuItem>
<Separator/>
<MenuItem Header="_Exit" Name="exit"/>
</MenuItem>
<MenuItem Header="_Help">
    <MenuItem Header="_About Middleshire Bell Ringers" Name="about" >
        <MenuItem.Icon>
            <Image Source="Ring.bmp"/>
        </MenuItem.Icon>
    </MenuItem>
</MenuItem>
</Menu>
```

- 18. 最后的调整是确保菜单项的文本与窗体其余部分的样式保持一致。在 XAML 窗格中，编辑顶级 menu1 元素的定义，并将 Style 属性设置为 BellRingersFontStyle 样式，如此处所示的粗体：

```xml
<Menu Style="{StaticResource bellRingersFontStyle}" ... Name="menu1" ... >
```

请注意，子菜单项会自动继承包含它们的顶级菜单项的样式。

- 19. 在“调试”菜单上，单击“启动但不调试”以再次生成并运行应用程序。

当窗体出现时，单击“文件”菜单。您现在应该能看到菜单项的文本以正确字体显示，并且图标随子菜单项一起出现，如下所示：

![](img/d9ef2aad03011fc9c19e1bfdac39751d_513_0.png)

- 20. 关闭窗体，并返回到 Visual Studio 2010。

## 菜单项的类型

您一直在使用 MenuItem 元素向 Menu 控件添加子菜单项。您已了解，可以将顶级菜单中的项指定为 MenuItem 元素，然后添加嵌套的 MenuItem 元素来定义菜单结构。如果要创建级联菜单，嵌套的 MenuItem 元素本身还可以包含进一步嵌套的 MenuItem 元素。理论上，您可以将此过程继续到非常深的层次，但在实践中，您可能不应超过两个嵌套级别。

但是，您并不局限于使用 MenuItem 元素。您还可以将组合框、文本框以及大多数其他类型的控件添加到 WPF 菜单中。例如，以下菜单结构包含一个按钮和一个组合框：

```xml
<Menu ...>
    <MenuItem Header="Miscellaneous">
        <Button Content="Add new member" />
        <ComboBox>
            <ComboBox.Items>
                <ComboBoxItem>
                    Great Shevington
                </ComboBoxItem>
                <ComboBoxItem>
                    Little Mufford
                </ComboBoxItem>
                <ComboBoxItem>
                    Upper Gumtree
                </ComboBoxItem>
            </ComboBox.Items>
        </ComboBox>
        <ComboBox.Items>
            <ComboBoxItem>
                Downley Hatch
            </ComboBoxItem>
        </ComboBox.Items>
    </MenuItem>
</Menu>
```

在运行时，菜单结构如下所示：

![](img/d9ef2aad03011fc9c19e1bfdac39751d_514_0.png)

虽然在设计菜单时您有很大的自由度，但应努力保持简单，不要过于复杂。这样的菜单并不直观！

## 处理菜单事件

您迄今构建的菜单看起来非常漂亮，但单击其中的任何项时都不会执行任何操作。要使其功能化，您必须编写代码来处理各种菜单事件。当用户选择菜单项时，可能会发生多种不同的事件。有些事件比其他事件更有用。最常用的事件是 Click 事件，它在用户单击菜单项时发生。您通常捕获此事件以执行与菜单项关联的任务。

在以下练习中，您将了解更多关于菜单事件及其处理方法的信息。您将为 newMember 和 exit 菜单项创建 Click 事件。

New Member 命令的目的是让用户可以输入新成员的详细信息。因此，在用户单击 New Member 之前，窗体上的所有字段都应被禁用，Save Member Details 命令也是如此。当用户单击 New Member 命令时，您希望启用所有字段，重置窗体内容以便用户可以开始添加有关新成员的信息，并启用 Save Member Details 命令。

## 处理 New Member 和 Exit 菜单项事件

- 1. 在 XAML 窗格中，单击 firstName 文本框的定义。在“属性”窗口中，清除 IsEnabled 属性。（此操作会在 XAML 定义中将 IsEnabled 设置为 False。）

对 lastName、towerNames、isCaptain、memberSince、yearsExperience、methods 和 clear 控件以及 saveMember 菜单项重复此过程。

- 2. 在“设计视图”窗口的 XAML 窗格中，开始在 _New Member 菜单项的 XAML 描述中输入此处所示的粗体代码：`<MenuItem Header="_New Member" Name="newMember" Click=`

- 3. 在键入 = 字符后出现快捷菜单时，双击 <New Event Handler> 命令。

Visual Studio 会生成名为 newMember_Click 的事件方法，并将其与菜单项的 Click 事件关联。

> 提示 如果您打算为菜单项定义事件方法，请始终为其指定一个有意义的名称。如果不这样做，Visual Studio 会为 Click 事件生成名为 MenuItem_Click 的事件方法。如果您随后为其他也没有名称的菜单项创建 Click 事件方法，它们将分别命名为 MenuItem_Click_1、MenuItem_Click_2 等等。如果您有多个此类事件方法，可能很难确定哪个事件方法属于哪个菜单项。

- 4. 切换到显示 MainWindow.xaml.cs 文件的“代码和文本编辑器”窗口。（在“视图”菜单上，单击“代码”）

