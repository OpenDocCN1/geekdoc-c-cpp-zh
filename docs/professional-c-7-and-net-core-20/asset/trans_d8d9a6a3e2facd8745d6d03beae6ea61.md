

## 替换按钮的内容

按钮是一个 ContentControl，可以包含任何内容。以下示例向按钮添加了一个包含 Ellipse 和 TextBlock 的 Grid 控件。按钮还定义了一个 Click 事件，以演示它外观不同，但行为相同（代码文件 ControlsSample/Views/ButtonsPage.xaml）：

```xml
<Button Margin="12" Click="OnButtonClick">
    <Grid>
        <Ellipse Width="200" Height="90" Fill="red" />
        <TextBlock HorizontalAlignment="Center" VerticalAlignment="Center"
            Text="Click Me!" FontSize="24" />
    </Grid>
</Button>
```

![](img/f39ef1cbdb002552be11a83e02969baf_1190_0.png)

图 33-19

在图 33-19 中，可以看到按钮的新外观。Content 属性替换了前景，但按钮仍然具有默认背景。

> **注意** 要替换按钮的完整外观（包括背景），并使按钮变为非矩形，需要为按钮创建 ControlTemplate。有关如何实现此功能，请参见第 35 章。

## 使用 HyperlinkButton 进行链接

使用 HyperlinkButton 可以轻松激活其他应用。可以将 NavigateUri 属性设置为 URL，单击按钮将打开默认浏览器以打开网页。

```xml
<HyperlinkButton NavigateUri="https://csharp.christiannagel.com/"
    Content="C# Infos" Grid.Column="2"
    Style="{StaticResource TextBlockStyle}" FontSize="24" />
```

默认情况下，HyperlinkButton 看起来像浏览器中的链接。使用 HyperlinkButton 时，可以设置 NavigateUri 或定义 Click 事件，但不能同时使用两者。作为 Click 事件的操作，例如，可以以编程方式导航到另一个页面。导航在“导航”部分中进行说明。

不仅可以将 http:// 或 https:// 值分配给 NavigateUri 属性，还可以使用 ms-appx:// 来激活其他应用。

## 项控件

与 ContentControl 不同，ItemsControl 可以包含项列表。使用 ItemsControl 时，可以使用 Items 属性定义项，或使用数据绑定和 ItemsSource 属性填充它。不能同时使用两者。

| CONTROL | DESCRIPTION |
| :--- | :--- |
| ItemsControl | ItemsControl 是所有其他项控件的基类，也可以直接用于显示项列表。 |
| Pivot | Pivot 控件用于为应用程序创建选项卡式行为。有关此控件的更多信息，请阅读“导航”部分。 |
| AutoSuggestBox | AutoSuggestBox 取代了之前的 SearchBox。使用 AutoSuggestBox，用户可以输入文本，控件提供自动完成功能。有关使用此控件的更多信息，请阅读第 36 章“高级 Windows 应用”。 |
| ListBox<br>ComboBox<br>FlipView | ListBox、ComboBox 和 FlipView 是三个派生自基类 Selector 的项控件。Selector 派生自 ItemsControl，并添加了 SelectedItem 和 SelectedValue 属性，以便可以从集合中选择项。ListBox 显示用户可从中选择的列表。ComboBox 结合了 TextBox 和下拉列表，以便在使用更少屏幕空间的同时选择列表。FlipView 控件允许使用触摸交互翻阅项列表，同时只显示一项。 |
| ListView<br>GridView | ListView 和 GridView 派生自基类 ListViewBase，而 ListViewBase 派生自 Selector——因此这些是功能最强大的选择器。ListViewBase 提供额外的项拖放、项重新排序、添加标题和页脚，并允许选择多项。ListView 垂直显示项（但也可以创建模板使列表水平显示）。GridView 使用行和列显示项。 |

## 飞出

飞出用于在其他 UI 元素之上打开一个窗口——例如，上下文菜单。所有飞出都派生自基类 FlyoutBase。FlyoutBase 类定义了 Placement 属性，用于定义飞出的定位位置。它可以居中于屏幕，或定位在目标元素周围。

| CONTROL | DESCRIPTION |
| :--- | :--- |
| MenuFlyout | MenuFlyout 控件用于显示菜单项列表。 |
| Flyout | Flyout 控件可以包含一个项，可以使用 XAML 元素对其进行自定义。 |

## 数据绑定

数据绑定是基于 XAML 的应用程序中一个极其重要的概念。数据绑定将数据从 .NET 对象传递到 UI，或者反之。简单对象可以绑定到 UI 元素、对象列表以及 XAML 元素本身。使用数据绑定时，目标可以是 XAML 元素的任何依赖属性，CLR 对象的每个属性都可以作为源。因为 XAML 元素也提供 .NET 属性，所以每个 XAML 元素也可以作为源。图 33-20 显示了源和目标之间的连接。绑定定义了该连接。

![](img/f39ef1cbdb002552be11a83e02969baf_1191_0.png)

绑定支持目标和源之间的多种绑定模式。使用单向绑定时，源信息会传递到目标，但如果用户在用户界面中更改信息，源不会更新。若要更新源，则需要双向绑定。

下表显示了绑定模式及其要求。

| BINDING MODE | DESCRIPTION |
| :--- | :--- |
| One-time | 绑定从源到目标，仅在应用程序启动或数据上下文更改时发生一次。在此模式下，您将获得数据的快照。 |
| One-way | 绑定从源到目标。这对于只读数据很有用，因为无法从用户界面更改数据。若要获取用户界面的更新，源必须实现 INotifyPropertyChanged 接口。 |
| Two-way | 使用双向绑定时，用户可以从 UI 更改数据。绑定双向发生——从源到目标，以及从目标到源。源需要实现读/写属性，以便可以从 UI 将更改更新到源。 |
| One-way-to-source | 使用单向到源绑定时，如果目标属性更改，则会更新源对象。此绑定在 UWP 中不可用，但在 WPF 和 Xamarin 中可用。 |

> **注意** UWP 支持两种绑定类型。使用 Binding 标记扩展的传统绑定，以及使用 x:Bind 标记扩展的新编译绑定。请注意，这些绑定类型之间的绑定模式默认值不同，因此最好始终指定绑定模式。本节主要关注新的编译绑定。在“传统绑定”部分中，将对旧绑定类型进行比较。

除了绑定模式之外，数据绑定还涉及许多方面。本节提供对简单 .NET 对象的绑定以及对列表的绑定。使用更改通知，UI 会随绑定对象的更改而更新。本节还描述了动态选择数据模板。

让我们从 DataBindingSamples 示例应用程序开始。该应用显示书籍列表，并允许用户选择一本书以查看书籍详细信息。

## 使用 INotifyPropertyChanged 进行更改通知

首先，创建模型。为了在属性值更改时获得用户界面更新，需要实现 INotifyPropertyChanged 接口。为了重用此实现，创建了实现该接口的 BindableBase 类。该接口定义了 PropertyChanged 事件处理程序。此事件由 OnPropertyChanged 方法触发。Set 方法用于更改属性值并触发 PropertyChanged 事件。如果要设置的值与当前值相同，则不会触发事件，该方法只返回 false。仅当值不同时，才会将属性设置为新值，并触发 PropertyChanged 事件。此方法使用带有 CallerMemberName 特性的 C# 调用方信息功能。将参数 propertyName 定义为带有此特性的可选参数，C# 编译器会通过该参数传递属性名称，因此无需在代码中添加硬编码字符串（代码文件 DataBindingSamples/Models/BindableBase.cs）：

```
public abstract class BindableBase : INotifyPropertyChanged
{
}
```

