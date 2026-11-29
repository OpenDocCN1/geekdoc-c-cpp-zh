
你的应用必须满足以下前提条件：

- 已激活的搜索契约
- 用于显示建议的回调函数
- 实际搜索的入口方法
- 搜索结果页面
- （可选）搜索结果详情页面

听起来虽然相当复杂，在实现上也颇为棘手，因此 Microsoft 在“添加元素(Windows Store/搜索契约)”的前提下提供了相应的结果列表页面。不幸的是，点击此模板后，最初的喜悦很快就会消退，因为其实现有些复杂和混乱。因此，我们宁愿为您介绍一个自定义解决方案，您可以根据自己的需求（无论是搜索算法还是显示效果）进行调整。

## 界面

首先创建一个新的应用项目，并插入三个标准页面：

- 一个页面 (MainPage.xaml) 作为常规主窗体（对应常规程序功能），
- 一个用于显示结果列表的页面 (SearchPage.xaml)，
- 一个用于显示结果详情的页面 (DetailPage.xaml)。

在 SearchPage.xaml 中显示结果列表时，我们使用一个简单的 ListBox，因此 XAML 代码相当简短：

```
...
<ScrollViewer VerticalScrollBarVisibility="Auto" HorizontalScrollBarVisibility="Auto"
	Grid.Row="1" ZoomMode="Disabled" Margin="120,0,50,50">
	<ListBox Name="ListBox1" SelectionChanged="ListBox1_SelectionChanged_1" />
</ScrollViewer>
...
```

详情页面也仅限于基本内容，即用于显示结果的 TextBlock：

```
...
<ScrollViewer VerticalScrollBarVisibility="Auto" HorizontalScrollBarVisibility="Auto"
	Grid.Row="1" ZoomMode="Disabled" Margin="120,50,50,50">
	<TextBlock horizontalAlignment="Center" Name="txt1" FontSize="72" />
</ScrollViewer>
...
```

注意：打开清单文件 Package.appxmanifest，在“声明”下添加“搜索”条目。此处无需进行配置。

## 源代码 (App.xaml.cs)

至此，我们已抵达“控制中心”。首先，我们需要处理一些虚拟数据集，稍后将对其进行搜索。您也可以在此提供包含多个属性的更丰富集合，在本示例中，一个简单的名称列表就足够了：

```
...
```

以下命名空间使我们能够访问静态 SearchPane 类，借助该类可以控制和查询搜索面板：

```
using Windows.ApplicationModel.Search;
...
sealed partial class App : Application
{
```

我们“丰富”的搜索列表：

```
public static readonly string[] suchliste = {
 "Anton", "Berta", "Cäsar", "Doris", "Emil", "Friedrich", "Gustav", "Heinrich",
 "Ida", "Julius", "Konrad", "Ludwig", "Martha", "Martha", "Martha", "Otto", "Paula",
 "Bernhard", "Eberhard", "Eddy", "Egon", "Elke", "Edmonton", "Elmar", "Zacharias",
 "Zeno", "Pawel"
};
```

稍后的结果列表在此集中为应用管理，以便稍后在搜索页面上显示：

```
public static IEnumerable<string> ergebnisliste;
```

我们还将搜索面板中的搜索请求保存以供显示：

```
public static string suchanfrage = "";
```

用于在详情页面显示的最终搜索结果（一个条目）：

```
public static string ergebnis = "";
```

```
public App()
{
 this.InitializeComponent();
 this.Suspending += OnSuspending;
 }
```

当程序以常规方式 (OnLaunched) 启动时，我们将接入搜索面板，并通过事件提供一系列搜索建议：

```
protected override void OnLaunched(LaunchActivatedEventArgs args)
{
    ...
    Window.Current.Content = rootFrame;
    Window.Current.Activate();
    SearchPane.GetForCurrentView().SuggestionsRequested += OnSuchvorschlägeFiltern;
}
```

实际的事件处理程序：

```
void OnSuchvorschlägeFiltern(SearchPane sender,
    SearchPaneSuggestionsRequestedEventArgs args)
{
    var suchtext = args.QueryText.ToLower();

    var request = args.Request;
    if (!string.IsNullOrEmpty(suchtext))
    {
        request.SearchSuggestionCollection.AppendQuerySuggestions(
            suchliste.Where(s => s.ToLower().StartsWith(suchtext)).Take(5));
    }
}
```

> 注意：到目前为止，仅对搜索面板中的值输入做出了反应，并在面板中显示了一系列建议。

现在让我们来看触发实际搜索的操作，即用户确认搜索字段中的输入或从建议列表中选择一个条目。在这种情况下，将调用方法 OnSearchActivated。

```
protected override void OnSearchActivated(
    Windows.ApplicationModel.Activation.SearchActivatedEventArgs args)
{
    var previousContent = Window.Current.Content;
    var frame = previousContent as Frame;

    if (frame == null)
    {
        frame = new Frame();
        Window.Current.Content = frame;
        SearchPane.GetForCurrentView().SuggestionsRequested += OnSuchvorschlägeFiltern;
    }

    suchanfrage = args.QueryText.ToUpper();

    if (string.IsNullOrEmpty(suchanfrage))
        ergebnisliste = Enumerable.Empty<string>();
    else
        ergebnisliste = App.suchliste.Where(s => s.ToUpper().StartsWith(suchanfrage));

    Type zielpage = typeof(SearchPage);

    if (ergebnisliste.Count() == 1)
    {
        ergebnis = ergebnisliste.First();
        zielpage = typeof(DetailPage);
    }

    frame.Navigate(zielpage);
    Window.Current.Activate();
}
```

至此，我们的“控制中心”已完成。

## 源代码 (SearchPage.xaml.cs)

打开搜索页面时，我们首先使用结果列表作为标题，随后用于数据绑定以显示搜索结果：

```
public sealed partial class SearchPage : Search_Beispiel.Common.LayoutAwarePage
{
    ...
    protected override void OnNavigatedTo(NavigationEventArgs e)
    {
        if (App.ergebnisliste.Count() > 0)
            pageTitle.Text = "Suchergebnisse für " + App.suchanfrage + ":";
        else
            pageTitle.Text = "Keine Suchergebnisse für " + App.suchanfrage +
                " vorhanden:";
        ListBox1.ItemsSource = App.ergebnisliste;
        base.OnNavigatedTo(e);
    }
}
```

当在结果列表中选择一个条目时，我们只剩下一个最终结果，可以在详情页面上显示（此处也可执行其他操作）：

```
private void ListBox_SelectionChanged(object sender, SelectionChangedEventArgs e)
{
    string auswahl = (ListBox.SelectedItem as string);
    App.ergebnis = auswahl;
    this.Frame.Navigate(typeof(DetailPage));
}
```

## 源代码 (DetailPage.xaml.cs)

在此，我们示例性地仅限于显示搜索中最终选定的条目：

```
...
public sealed partial class DetailPage : Search_Beispiel.Common.LayoutAwarePage
{
    ...
    protected override void OnNavigatedTo(NavigationEventArgs e)
    {
        txt1.Text = App.ergebnis;
        base.OnNavigatedTo(e);
    }
}
```

## 测试

创建应用并启动它。现在通过 Charms 栏调用搜索。在潜在搜索应用列表中，您的应用也应该出现，并且可能已被标记。在搜索字段中输入字母 "E"，应用应在面板中显示一些建议：
