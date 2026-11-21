
## 实现网格页面 UI

由于我们选择了空白应用模板，此时项目中只添加了一个页面：MainPage.xaml。它目前是空的，因此我们需要做一些工作来实现初始网格显示（参见图 23.17）。请注意，在页面设计器中，我们有一个横向平板电脑的图形表示。这是添加到窗口中的非功能性装饰，用于让开发者能够清楚地在目标设备上可视化其应用程序。在设计器窗口的左侧是一个新的工具窗口（设备窗口），它会更改设计器显示内容的方式。你可以移除设备边框装饰，更改模拟设备屏幕的屏幕尺寸或分辨率，甚至将显示切换到不同的方向模式。

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_1122_0.png)

图 23.17 使用空白应用模板入门。

打开 MainPage.xaml，查看 XAML 代码。我们需要修改现有的 Grid 元素，使其包含两行。顶行将包含我们的应用名称，底行将包含图片的 GridView。

单击此处查看代码图片

```
<Grid.RowDefinitions>
    <RowDefinition Height="140" />
    <RowDefinition Height="*" />
</Grid.RowDefinitions>
```

接下来是 GridView 的实现。GridView 有三个基本属性需要 XAML：我们需要为 GridView 的 SelectionChanged 事件创建事件处理程序，我们需要一个 ItemTemplate 来显示我们的图片，并且需要将该 GridView 的 ItemsSource 设置为我们的图片列表。让我们暂时推迟最后一项，而是专注于事件处理程序和项模板。

在现有的 Grid 内部创建一个 GridView 元素并将其命名为 ImagesGridView；现在让 Visual Studio 在事件处理程序方面为你完成工作，方法是添加 SelectionChanged 事件并选择“新建事件处理程序”（参见图 23.18）。Visual Studio 将在代码隐藏文件中为我们生成代码桩。

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_1123_0.png)

图 23.18 创建 SelectionChanged 事件处理程序。

同样在 GridView 元素内部，我们需要建立到数据模型的链接。将 ItemsSource 属性设置为绑定到名为 Images 的对象。（该对象目前尚不存在，但我们稍后会创建它。）

单击此处查看代码图片

```
ItemsSource="{Binding Images}"
```

你的 GridView 声明现在应该如下所示：

单击此处查看代码图片

```
<GridView x:Name="ImagesGridView" Grid.Row="1"
HorizontalAlignment="Left" VerticalAlignment="Top"
SelectionMode="Single"
Padding="120,126,120,50"
SelectionChanged="ImagesGridView_SelectionChanged"
ItemsSource="{Binding Images}"
/>
```

现在需要一个项模板。模板提供了数据在 GridView 中显示方式的结构。在我们的情况中，我们只是显示一张图片，而 XAML 有一个专门用于此目的的 Image 元素。
要在 GridView 中嵌入 Image 元素，语法如下：

单击此处查看代码图片

```
<GridView.ItemTemplate>
    <DataTemplate>
        <Grid HorizontalAlignment="Stretch">
            <Grid.RowDefinitions>
                <RowDefinition Height="175"/>
            </Grid.RowDefinitions>
            <Image Grid.Row="0" Height="175"
                Width="275"
                Source="{Binding Image}"
                Stretch="UniformToFill"/>
        </Grid>
    </DataTemplate>
</GridView.ItemTemplate>
```

最后还有一个小的清理工作：打开 App.xaml 文件，向资源字典中添加一个键为 AppName 的静态字符串，用于存储我们应用程序的名称。这将在页面的标题区域中使用。

单击此处查看代码图片

```
<Application
    x:Class="XamlImageViewer.App"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/x"
    xmlns:local="using:XamlImageViewer">

    <Application.Resources>
        <ResourceDictionary>
            <ResourceDictionary.MergedDictionaries>

                <!--- Styles that define common aspects
            of the platform look
            and feel.
            Required by Visual Studio project
            and item templates
            -->
                <ResourceDictionary
                    Source="Common/StandardStyles.xaml"/>
            </ResourceDictionary.MergedDictionaries>

            <x:String x:Key="AppName">Xaml Image
Viewer</x:String>
        </ResourceDictionary>
    </Application.Resources>
</Application>
```

我们将通过一个绑定到该静态字符串的简单 TextBlock，在页面的标题区域（即最外层 Grid 的顶行）中引用应用程序名称。

单击此处查看代码图片

```
<TextBlock x:Name="pageTitle" Grid.Row="0"
	IsHitTestVisible="false"
	Style="{StaticResource PageHeaderTextStyle}"
	Text="{StaticResource AppName}"
	Margin="50,0,0,50"
	/>
```

就这样，我们主页面的 UI 结构就搭建好了。

## 创建数据模型

在基础 UI 就绪后，我们将注意力转向将保存图片信息的类。我们需要两个类：一个用于存储图片列表（从图片库获取），另一个用于封装每个图片文件。

向项目中添加一个新类并将其命名为 ImageFile。为此类添加三个属性：一个名为 FileName 的字符串属性，一个名为 Image 的 ImageSource 属性，以及一个名为 Rating 的整数属性。所有这些属性都应由私有字段（分别名为 _fileName、_image 和 _rating）支持，并应实现 getter 和 setter。

单击此处查看代码图片

```
string _fileName;
private ImageSource _image = null;
private int _rating = 0;

public string FileName
{
    get { return _fileName; }
    set { _fileName = value; }
}

public int Rating
{
    get { return _rating; }
    set { _rating = value; }
}

public ImageSource Image
{
    get { return this._image; }
    set { this._image = value; }
}
```

因为此对象将包含在集合中，我们希望知道属性何时更改以便将更改信号回父集合，因此我们将在此处使用 INotifyPropertyChanged 模式。

首先让 ImageFile 类继承自 INotifyPropertyChanged。然后声明一个名为 PropertyChanged 的事件处理程序。

单击此处查看代码图片

```
public event PropertyChangedEventHandler
PropertyChanged;
```

接下来，实现一个 OnPropertyChanged 例程。

单击此处查看代码图片

```
private void OnPropertyChanged(string propertyName)
{
    if (PropertyChanged != null)
    {
        PropertyChanged(this, new
        PropertyChangedEventArgs(propertyName));
    }
}
```

在每个属性的 set 访问器中，包含对 OnPropertyChanged 的调用，传入属性名。

单击此处查看代码图片

```
public string FileName
{
    get { return _fileName; }
    set { _fileName = value;
    OnPropertyChanged("FileName"); }
}
```

```
public int Rating
{
    get { return _rating; }
    set { _rating = value; OnPropertyChanged("Rating"); }
}
```

```
public ImageSource Image
{
    get { return this._image; }
    set { this._image = value;
    OnPropertyChanged("Image"); }
}
```

实际的位图（即图片文件）是通过 Image 属性赋值的。让我们编写一个 SetImage 例程，它将接收文件，从该文件创建一个位图对象，然后将其赋值给我们的 Image 属性。

单击此处查看代码图片

```
public async void SetImage(StorageFile file)
{
    IRandomAccessStream fileStream =
    await
    file.OpenAsync(Windows.Storage.FileAccessMode.Read);
    BitmapImage bitmap = new BitmapImage();
    bitmap.SetSource(fileStream);
    Image = bitmap;
}
```

在继续之前，还有一个最后的功能需要添加：一个方法，它将检查文件的 Rating 属性，将其从 0–100 的值转换为 0–5 的值，然后将其赋值给我们的 ImageFile 的 Rating 属性。图片属性保存在 WinRT 类 ImageProperties 中，我们直接通过 StorageFile 实例的 GetImagePropertiesAsync 方法来填充它。

单击此处查看代码图片

```
public async void SetRating(StorageFile file)
```
