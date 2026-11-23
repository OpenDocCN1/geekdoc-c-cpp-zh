

![](img/f39ef1cbdb002552be11a83e02969baf_1201_0.png)

## 图 33-24

## 导航

如果您的应用程序由多个页面组成，则需要能够在这些页面之间导航。有不同的应用程序结构可供导航，例如使用汉堡按钮导航到不同的根页面，或使用不同的选项卡并替换选项卡项。

如果您需要为用户提供导航方式，导航的核心是 Frame 类。Frame 类使用户能够使用 Navigate 方法导航到特定页面，并可选地传递参数。Frame 类保留用户已导航到的页面堆栈，从而可以后退、前进、限制堆栈中的页面数量等。

导航的一个重要方面是具备后退导航的能力。以下部分将向您展示 Windows 10 中使用后退导航的方式。

## 导航到初始页面

让我们开始创建一个带有多个页面的 Windows 应用程序以进行导航。模板生成的代码包含 App 类中的 OnLaunched 方法，其中实例化了一个 Frame 对象，然后通过调用 Navigate 方法导航到 MainPage（代码文件 PageNavigation/App.xaml.cs）：

```
protected override void OnLaunched(LaunchActivatedEventArgs e)
{
    Frame rootFrame = Window.Current.Content as Frame;
    if (rootFrame == null)
    {
        rootFrame = new Frame();
        rootFrame.NavigationFailed += OnNavigationFailed;
        if (e.PreviousExecutionState == ApplicationExecutionState.Terminated)
        {
            //TODO: Load state from previously suspended application
        }
        Window.Current.Content = rootFrame;
        if (rootFrame.Content == null)
        {
            rootFrame.Navigate(typeof(MainPage), e.Arguments);
        }
        Window.Current.Activate();
    }
}
```

> 注意 源代码中有一个 TODO 注释，用于从先前挂起的应用程序加载状态。如何处理挂起在第 36 章中有说明。

Frame 类保留已访问页面的堆栈。GoBack 方法可以在该堆栈中后退（如果 CanGoBack 属性返回 true），而 GoForward 方法可在后退导航后向前导航一个页面。Frame 类还提供多个导航事件，例如 Navigating、Navigated、NavigationFailed 和 NavigationStopped。

要查看导航的实际效果，除了 MainPage 之外，还创建了 SecondPage 和 ThirdPage 页面以在这些页面之间导航。从 MainPage，您可以通过传递一些数据导航到 SecondPage，并从 SecondPage 导航到 ThirdPage。

由于这些页面之间存在共同功能，因此创建了基类 NavigationPage，所有这些页面都从中派生。NavigationPage 类从基类 Page 派生并实现接口 INotifyPropertyChanged 以进行用户界面更新（代码文件 PageNavigation/NavigationPage.cs）：

```
public abstract class NavigationPage : Page, INotifyPropertyChanged
{
    public event PropertyChangedEventHandler PropertyChanged;

    protected virtual void OnPropertyChanged(
        [CallerMemberName] string propertyName = null)
    {
        PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(propertyName));
    }

    protected bool SetProperty<T>(ref T item, T value,
        [CallerMemberName] string propertyName = null)
    {
        if (EqualityComparer<T>.Default.Equals(item, value)) return false;
        item = value;
        OnPropertyChanged(propertyName);
        return true;
    }

    private string _navigationMode;
    public string NavigationMode
    {
        get => _navigationMode;
        set => SetProperty(ref _navigationMode, value);
    }

    // ...
}
```

## 重写 Page 类导航

Page 类是 NavigationPage（以及 XAML 页面）的基类，定义了导航中使用的方法。当页面被导航到时，会调用方法 OnNavigatedTo。在此页面中，您可以读取导航的方式（NavigationMode 属性）和导航参数。方法 OnNavigatingFrom 是导航离开页面时首先调用的方法。在此处，可以取消导航。当导航离开页面时，最后会调用方法 OnNavigatedFrom。这些方法是与 OnNavigatedTo 方法一起分配的资源的一部分（代码文件 PageNavigation/App.xaml.cs）：

```
public abstract class NavigationPage : Page, INotifyPropertyChanged
{
    ...
    protected override void OnNavigatedTo(NavigationEventArgs e)
    {
        base.OnNavigatedTo(e);
        NavigationMode = $"Navigation Mode: {e.NavigationMode}";
        ...
    }
    protected override void OnNavigatingFrom(NavigatingCancelEventArgs e)
    {
        base.OnNavigatingFrom(e);
    }
    protected override void OnNavigatedFrom(NavigationEventArgs e)
    {
        base.OnNavigatedFrom(e);
    }
}
```

## 在页面之间导航

让我们实现这三个页面。要使用 NavigationPage 类，需要修改代码隐藏文件以使用 NavigationPage 作为基类（代码文件 PageNavigation/MainPage.xaml.cs）：

```
public sealed partial class MainPage : NavigationPage
{
    // ...
}
```

基类的更改也需要在 XAML 文件中体现，使用 NavigationPage 元素而不是 Page（代码文件 PageNavigation/MainPage.xaml）：

```
<local:NavigationPage
    x:Class="PageNavigation.MainPage"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:local="using:PageNavigation"
    xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
    xmlns:d="http://schemas.openxmlformats.org/markup-compatibility/2006"
    mc:Ignorable="d">
```

mainPanel 包含一个 TextBlock 元素，该元素绑定到在 BasePage 中声明的 NavigationMode 属性，以及一个 Button 控件，其 Click 事件绑定到方法 OnNavigateToSecondPage（代码文件 PageNavigation/MainPage.xaml）：

```
<StackPanel Orientation="Vertical">
    <TextBlock Style="{StaticResource TitleTextBlockStyle}" Margin="8">
    Main Page</TextBlock>
    <TextBlock Text="{x:Bind NavigationMode, Mode=OneWay}" Margin="8" />
    <Button Content="Navigate to SecondPage" Click="OnNavigateToSecondPage"
    Margin="8" />
</StackPanel>
```

处理程序方法 OnNavigateToSecondPage 使用 Frame.Navigate 导航到 SecondPage。Frame 是 Page 类的一个属性，返回 Frame 实例（代码文件 PageNavigation/MainPage.xaml.cs）：

```
public void OnNavigateToSecondPage()
{
    Frame.Navigate(typeof(SecondPage));
}
```

当您从 SecondPage 导航到 ThirdPage 时，会将一个参数传递到目标页面。参数可以在绑定到 Data 属性的 TextBox 中输入（代码文件 PageNavigation/SecondPage.xaml）：

```
<StackPanel Orientation="Vertical">
    <TextBlock Style="{StaticResource TitleTextBlockStyle}" Margin="8">
    Second Page</TextBlock>
    <TextBlock Text="{x:Bind NavigationMode, Mode=OneWay}" Margin="8" />
    <TextBox Header="Data" Text="{x:Bind Data, Mode=TwoWay}" Margin="8" />
    <Button Content="Navigate to Third Page" Click="OnNavigateToThirdPage" Margin="8" />
</StackPanel>
```

在代码隐藏文件中，Data 属性被传递到 Navigate 方法（代码文件 PageNavigation/SecondPage.xaml.cs）：

```
public string Data { get; set; }
public void OnNavigateToThirdPage()
{
    Frame.Navigate(typeof(ThirdPage), Data);
}
```

接收到的参数在 ThirdPage 中检索。在 OnNavigatedTo 方法中，NavigationEventArgs 通过 Parameter 属性接收参数。Parameter 属性的类型为 object，因为您可以通过页面导航传递任何数据（代码文件 PageNavigation/ThirdPage.xaml.cs）：

```
protected override void OnNavigatedTo(NavigationEventArgs e)
{
    base.OnNavigatedTo(e);
    Data = e.Parameter as string;
}
```

```
private string _data;
public string Data
{
    get => _data;
    set => SetProperty(ref _data, value);
}
```

## 后退按钮

当应用程序中有导航时，有必要包含一种后退方式。在 Windows 8 中，自定义后退按钮位于页面的左上角。在 Windows 10 中，您仍然可以这样做。确实，
