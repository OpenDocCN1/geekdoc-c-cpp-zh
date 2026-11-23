

```
LargeImageSource="{Binding Metadata.ImageUri,
    Converter="{StaticResource BitmapConverter}}" />
</DataTemplate>
</RibbonGroup.ItemTemplate>
</RibbonGroup>
```

要从 ImageUri 属性返回的链接获取图像，已实现一个值转换器，它返回一个 BitmapImage（代码文件 WPFCalculator/Calculator/UriToBitmapImageConverter.cs）：

```
public class UriToBitmapImageConverter : IValueConverter
{
    public object Convert(object value, Type targetType, object parameter,
        CultureInfo culture)
    {
        BitmapImage image = null;
        string uri = value.ToString();
        if (!string.IsNullOrEmpty(uri))
        {
            var stream = File.OpenRead(Path.Combine(
                Properties.Settings.Default.AddInDirectory, uri));
            image = new BitmapImage();
            image.BeginInit();
            image.StreamSource = stream;
            image.EndInit();
            return image;
        }
        else
        {
            return null;
        }
    }

    public object ConvertBack(object value, Type targetType, object parameter,
        CultureInfo culture)
    {
        throw new NotImplementedException();
    }
}
```

> 注意：WPF 值转换器在第 36 章“使用 WPF 的业务应用程序”中讨论。

图 30-5 显示了正在运行的应用程序，其中读取了计算器扩展的元数据——它包括图像、标题和描述。

![](img/9fdff676649c44eb6299d9627f96c2c3_948_0.png)

## 容器和导出提供程序

借助容器，可以简化部件的导入。承载部件的类型定义在命名空间 System.ComponentModel.Composition.Hosting 中。类 CompositionContainer 是部件的容器。在此类的构造函数中，可以分配多个 ExportProvider 对象，以及一个 ComposablePartCatalog。目录是部件的来源，将在下一节中讨论。导出提供程序使您可以通过重载的 GetExport<> 方法以编程方式访问所有导出。导出提供程序用于访问目录，而 CompositionContainer 本身也是一个导出提供程序。这使得可以在其他容器中嵌套容器。

当调用 Compose 方法时加载部件（如果它们不是延迟加载的）。到目前为止，示例已使用 ComposeParts 方法，如 InitializeContainer 方法所示（代码文件 WPF\Calculator\Calculator\CalculatorManager.cs）：

```
public async void InitializeContainer()
{
    catalog = new DirectoryCatalog(
        Properties.Settings.Default.AddInDirectory);
    container = new CompositionContainer(catalog);
    catalog.Import += new ImportEventHandler(
        delegate(object sender, ImportEventArgs e)
        {
            textStatus.Text += String.Format("{0}\n", e.StatusMessage);
        });
    await Task.Run(() =>
    {
        container.ComposeParts(catalogImport);
    });
    await InitializeOperationsAsync();
}
```

ComposableParts 是一个与类 AttributedModelServices 定义的扩展方法，它提供使用特性和 .NET 反射来访问部件信息并将部件添加到容器中的方法。不使用此扩展方法，您可以使用 CompositionContainer 的 Compose 方法。Compose 方法与类 CompositionBatch 配合使用。CompositionBatch 可用于定义应添加到或从容器中删除的哪些部件。方法 AddPart 和 RemovePart 有重载，可添加带有特性的部件（catalogImport 是 CalculatorImport 类的实例，包含 Import 特性）或派生自基类 ComposablePart 的部件：

```
var batch = new CompositionBatch();
batch.AddPart(catalogImport);
container.Compose(batch);
```

计算器宿主应用程序使用的两种部件以相同的方式进行搜索。实现接口 ICalculator 的部件在应用程序启动时立即实例化。ICalculatorExtension 部件仅在用户单击功能区控件中的部件信息时才实例化。单击功能区控件上的按钮会调用 OnActivateExtension 处理程序方法。在此方法的实现中，所选 ICalculatorExtension 部件通过使用 Lazy<T> 类型的 Value 属性进行实例化。然后将引用添加到 ActivatedExtensions 集合（代码文件 WPF\Calculator\Calculator\MainWindow.xaml.cs）：

```
private void OnActivateExtension(object sender, ExecutedRoutedEventArgs e)
{
    var button = e.OriginalSource as RibbonButton;
    if (button != null)
    {
        Lazy<ICalculatorExtension> control = button.Tag as
        Lazy<ICalculatorExtension>;
        FrameworkElement el = control.Value.UI;
        viewModel.ActivatedExtensions.Add(control);
    }
}
```

所有已激活的 ICalculatorExtension 部件均显示为 TabControl 元素中的 TabItem，因为 TabControl 绑定到 ActivatedExtensions 属性。对于 TabItem 控件，同时定义了 ItemTemplate 和 ContentTemplate。ItemTemplate 定义一个标题以显示标题和一个关闭部件的按钮；ContentTemplate 通过使用 UI 属性访问部件的用户界面（XAML 文件 WPF/Calculator/MainWindow.xaml）：

```
<TabControl Grid.Row="1" Grid.Column="1" Margin="2">
    <TabControl.ItemsSource="{Binding ActivatedExtensions}">
    <TabControl.ContentTemplate>
        <DataTemplate>
            <ContentPresenter Content="{Binding Value.UI}" />
        </DataTemplate>
    </TabControl.ContentTemplate>
    <TabControl.ItemTemplate>
        <DataTemplate>
            <DockPanel Orientation="Horizontal" Margin="0">
                <TextBlock Text="{Binding Metadata.Title}" Margin="0" />
                <Button Content="X" Margin="5,1"
                    Command="local:CalculatorCommands.CloseExtension"
                    Tag="{Binding}" />
            </DockPanel>
        </DataTemplate>
    </TabControl.ItemTemplate>
</TabControl>
```

ItemTemplate 中的关闭按钮激活 CloseExtension 命令。这会调用 OnCloseExtension 处理程序方法，从而将部件从 ActivatedExtensions 集合中移除（代码文件 WPF/Calculator/MainWindow.xaml.cs）：

```
private void OnCloseExtension(object sender, ExecutedRoutedEventArgs e)
{
    Button b = e.OriginalSource as Button;
    if (b != null)
    {
        Lazy<ICalculatorExtension> ext = b.Tag as Lazy<ICalculatorExtension>;
        if (ext != null)
        {
            viewModel.ActivatedExtensions.Remove(ext);
        }
    }
}
```

使用导出提供程序，可以通过实现 ExportsChanged 事件的处理程序来获取添加和移除的导出的信息。类型为 ExportsChangedEventArgs 的参数 e 包含已添加导出和已移除导出的列表，这些列表写入到 Status 属性（代码文件 WPF/Calculator/Calculator/CalculatorManager.cs）：

```
container = new CompositionContainer(catalog);
container.ExportsChanged += (sender, e) =>
{
    var sb = new StringBuilder();
    foreach (var item in e.AddedExports)
    {
        sb.AppendFormat("added export {0}\n", item.ContractName);
    }
    foreach (var item in e.RemovedExports)
    {
        sb.AppendFormat("removed export {0}\n", item.ContractName);
    }
    vm.Status += sb.ToString();
});
```

## 目录

目录定义 MEF 搜索请求部件的位置。示例应用程序使用 DirectoryCatalog 从指定目录加载包含部件的程序集。使用 DirectoryCatalog，您可以通过 Changed 事件更改信息并遍历所有添加和移除的定义。DirectoryCatalog 本身不注册文件系统更改。相反，您需要调用 DirectoryCatalog 的 Refresh 方法，如果自上次读取以来进行了更改，则会触发 Changing 和 Changed 事件（代码文件 MEF/Calculator/CalculatorManager.cs）：

```
public async void InitializeContainer()
{
    catalog = new DirectoryCatalog(Properties.Settings.Default.AddInDirectory);

    catalog.Changed += (sender, e) =>
    {
        var sb = new StringBuilder();

        foreach (var definition in e.AddedDefinitions)
        {
            foreach (var metadata in definition.Metadata)
            {
                sb.AppendFormat("added definition with metadata - Key: {0}, " +
                    "Value: {1}\n", metadata.Key, metadata.Value);
            }
        }

        foreach (var definition in e.RemovedDefinitions)
        {
            foreach (var metadata in definition.Metadata)
            {
                sb.AppendFormat("removed definition with metadata - Key: {0}, " +
                    "Value: {1}\n", metadata.Key, metadata.Value);
            }
        }

        vm.Status += sb.ToString();
    };

    container = new CompositionContainer(catalog);

    //...
}
```

> 注意：要立即收到目录中加载的新加载项的通知，可以使用 System.IO.FileSystemWatcher 注册加载项目录的更改，并使用 FileSystemWatcher 的 Changed 事件调用 DirectoryCatalog 的 Refresh 方法。

