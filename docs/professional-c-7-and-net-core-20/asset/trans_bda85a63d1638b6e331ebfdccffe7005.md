

## NAVIGATION

应用的根页面包含 TabbedPage，而 TabbedPage 本身又包含 NavigationPage。NavigationPage 定义了 Navigation 属性，该属性返回一个初始化 INavigation 接口的对象。有了这个，你可以使用 PushAsync 方法导航到另一个页面，并使用 PopAsync 方法返回。

借助 .NET Standard Library“框架”，定义了带有以下方法的 INavigationService：

```csharp
public interface INavigationService
{
    Task NavigateToAsync(string page);
    Task GoBackAsync();
    string CurrentPage { get; }
}
```

现在需要为 Xamarin.Forms 提供特定实现。此初始化使用 INavigation 接口进行导航（代码文件 BooksApp/Services/XamarinNavigationService.cs）：

```csharp
public class XamarinNavigationService : INavigationService
{
    private Dictionary<string, Func<Page>> _pages =
        new Dictionary<string, Func<Page>>
        {
            [PageNames.BookDetailPage] = () => new BookDetailPage()
        };

    private INavigation _navigation;

    private INavigation Navigation
    {
        get => _navigation ?? (_navigation = _initializeNavigation.Navigation);
    }

    public string CurrentPage => throw new NotImplementedException();

    private readonly XamarinInitializeNavigationService _initializeNavigation;

    public XamarinNavigationService(
        XamarinInitializeNavigationService initializeNavigation)
    {
        _initializeNavigation = initializeNavigation;
    }

    public Task GoBackAsync() => Navigation.PopAsync();

    public Task NavigateToAsync(string pageName) =>
        Navigation.PushAsync(_pages[pageName]());
}
```

现在还需要 XamarinInitializeNavigationService 来进行初始化。此类仅定义 XamarinNavigationService 类使用的 SetNavigation 方法和 Navigation 属性（代码文件 BooksApp/Services/XamarinInitializeNavigationService.cs）：

```csharp
public class XamarinInitializeNavigationService
{
    public void SetNavigation(INavigation navigation) =>
        _navigation = navigation;

    private INavigation _navigation;

    private INavigation Navigation => _navigation ??
        throw new ArgumentException("Navigation not initialized!");
}
```

现在需要从可用 NavigationPage 的页面设置 Navigation 属性——即 MainPage 的代码隐藏文件（代码文件 BooksApp/Views/MainPage.xaml.cs）：

```csharp
[XamlCompilation(XamlCompilationOptions.Compile)]
public partial class MainPage : TabbedPage
{
    public MainPage()
    {
        InitializeComponent();

        (Application.Current as App).AppServices
            .GetService<Xamarin.InitializeNavigationService>()
            .SetNavigation(navigationPage.Navigation);
    }
}
```

## 布局

关于页面使用 Grid 和 StackLayout 排列其子项。Grid 控件允许定义行和列——如同使用 UWP Grid 控件一样——支持 auto、star 和 fixed 大小（代码文件 BooksApp/Views/AboutPage.xaml）：

```xml
<?xml version="1.0" encoding="utf-8" ?>
<ContentPage xmlns="http://xamarin.com/schemas/2014/forms"
    xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
    xmlns:BookAppX.Views.AboutPage>
    <Grid>
        <Grid.RowDefinitions>
            <RowDefinition Height="Auto" />
            <RowDefinition Height="*" />
        </Grid.RowDefinitions>
        <StackLayout BackgroundColor="{StaticResource Resource Accent}">
            VerticalOptions="FillAndExpand" HorizontalOptions="Fill">
            <StackLayout Orientation="Horizontal" HorizontalOptions="Center">
                VerticalOptions="FillAndExpand" HorizontalOptions="FillAndExpand">
                ContentView Padding="0, 40, 0, 40" VerticalOptions="Center"
                    Image Source="xamarin_logo.png" VerticalOptions="Center"
                    HeightRequest="64">
                    <Image.Source>
                        <FileImageSource FileTypeArguments="{ImageSource}">
                            <On Platform="UWP" Value="Assets/xamarin_logo.png" />
                        </OnPlatform>
                    </Image.Source>
                </Image>
            </ContentView>
        </StackLayout>
    </StackLayoutView>
</StackLayout>
<ScrollView>
    <StackLayout Orientation="Vertical" Padding="16, 40, 16, 40" Spacing="10">
        <Label FontSize="22">
            <Label.FormattedText>
                <FormattedString>
                    <Span Text="AppName"
                          FontAttributes="Bold" FontSize="22" />
                    <Span Text=" " />
                    <Span Text="1.0" />
                    <Span ForegroundColor="{StaticResource LightTextColor}" />
                    <FormattedString.Spans>
                </FormattedString>
            </Label.FormattedText>
        </Label>
    </StackLayout>
</ScrollView>
</ContentPage>
```

```xml
<Label>
    <Label.FormattedText>
        <FormattedString>
            <FormattedString.Spans>
                <Span Text="This is a sample app for " />
                <Span Text="Professional C# 7 and .NET Core 2.0"
                    FontAttributes="Bold" />
                <Span Text="." />
            </FormattedString.Spans>
        </FormattedString>
    </Label.FormattedText>
</Label>
<Label>
    <Label.FormattedText>
        <FormattedString>
            <FormattedString.Spans>
                <Span Text="This sample shares code with " />
                <Span Text="iOS, Android, and Windows" FontAttributes="Bold" />
                <Span Text="." />
            </FormattedString.Spans>
        </FormattedString>
    </Label.FormattedText>
</Label>
<Label>
    <Button Margin="0,18,0,0" Text="Learn more" Command="{Binding ViewModel.OpenWebCommand, Mode=OneWay}"
        BackgroundColor="{StaticResource Primary}" TextColor="White" />
</ScrollView>
</Grid>
</ContentPage>
```

| Xamarin.Forms 控件 | UWP 控件 | 描述 |
|---|---|---|
| Grid | Grid | 使用 star、auto 和 fixed 大小将内容组织为行和列 |
| StackLayout | StackPanel | 水平或垂直依次组织子项 |
| AbsoluteLayout | Canvas | 使用附加属性 AbsoluteLayout.LayoutBounds 和 AbsoluteLayout.LayoutFlags 以绝对坐标定位子元素 |
| RelativeLayout | RelativePanel | 相对于其他控件排列控件 |

关于页面还有其他一些有趣的方面。使用 OnPlatform 元素，可以根据平台定义不同的 XAML 元素和属性。对于 Image 元素，Source 属性设置为 PNG 文件。该文件对 Android 和 iOS 有效，但对于 Windows，文件存储在 Assets 文件夹中。仅为 UWP 不同设置 Source 属性是通过 OnPlatform 元素定义的：

```xml
<Image Source="xamarin_logo.png" VerticalOptions="Center"
    HeightRequest="64">
    <Image.Source>
        <OnPlatform x:TypeArguments="ImageSource">
            <On Platform="UWP" Value="Assets/xamarin_logo.png" />
        </OnPlatform>
    </Image.Source>
</Image>
```

另一个有趣的部分是 Label 元素。与 UWP 的 TextBlock 类似，Label 不仅可以包含简单文本，还可以包含使用不同字体和颜色格式化的文本。有关 TextBlock 文本格式的更多信息，请参见第 36 章“高级 Windows”。使用 Label 的不同文本格式时，需要将 FormattedText 属性设置为 FormattedString：

```xml
<Label>
    <Label.FormattedText>
        <FormattedString>
            <FormattedString.Spans>
                <Span Text="This is a sample app for " />
                <Span Text="Professional C# 7 and .NET Core 2.0"
                    <Span.FontAttributes>
                        <OnPlatform x:TypeArguments="FontAttributes">
                            <On Platform="iOS" Value="Bold" />
                        </OnPlatform>
                    </Span.FontAttributes>
                </Span>
            </FormattedString.Spans>
        </FormattedString>
    </Label.FormattedText>
</Label>
```

## 视图

让我们深入了解一些视图类型，并将其与你已熟知的控件进行比较，如下表所示。

| Xamarin.Forms 控件 | UWP 控件 | 描述 |
|---|---|---|
| Button | Button | Button 响应触摸事件，类似于 UWP Button。但是，Button 不能包含任何内容——仅文本。 |
| Label | TextBlock | Label 不仅可以像 TextBlock 那样包含文本，还可以包含你在上一节中已见过的格式化文本。 |
| Editor Entry | TextBox | 与 UWP 不同，Xamarin.Forms 为多行编辑和单行编辑提供了不同的控件。若仅编辑一行，请使用 Entry 类。Editor 支持多行。 |
| SearchBar | AutoSuggestBox | SearchBar 在 UWP 中使用 AutoSuggestBox 进行呈现。 |
| Stepper | N/A | UWP 没有等效的 Stepper 控件。在 Xamarin.Forms 中，这是使用用户控件和两个按钮实现的。 |
| ListView | ListView | Xamarin.Forms 定义了具有类似 UWP ListView 功能的 ListView，用于使用 ItemTemplate 显示项目列表。 |
| ProgressBar | ProgressBar | Xamarin.Forms 定义了 ProgressBar 以显示进度信息，这与 UWP 类似。 |
| Switch | ToggleSwitch | Switch 类类似于你从 UWP 中熟知的 ToggleSwitch。 |

