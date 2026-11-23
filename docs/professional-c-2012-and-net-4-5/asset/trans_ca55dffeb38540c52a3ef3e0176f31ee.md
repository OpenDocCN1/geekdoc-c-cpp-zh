

使用从扩展方法 OpenStreamForReadAsync 返回的 .NET 流。接下来，使用数据协定序列化器执行反序列化：

```csharp
public async Task<IEnumerable<MenuCard>> ReadMenuCardsAsync()
{
    List<MenuCard> menuCards = new List<MenuCard>();
    StorageFolder folder = ApplicationData.Current.RoamingFolder;

    StorageFileQueryResult result = folder.CreateFileQuery();
    var options = new QueryOptions();
    options.IndexerOption = IndexerOption.DoNotUseIndexer;
    options.FolderDepth = FolderDepth.Shallow;
    options.FileTypeFilter.Add("*.xml");
    result.ApplyNewQueryOptions(options);
    var files = await result.GetFilesAsync();

    foreach (var file in files)
    {
        using (Stream stream = await file.OpenStreamForReadAsync())
        {
            try
            {
                var serializer = new DataContractSerializer(typeof(MenuCardData));
                object data = await Task<object>.Run(() => serializer.ReadObject(stream));
                MenuCard menuCard = (data as MenuCardData).ToMenuCard();
                menuCard.RestoreReferences();
                menuCards.Add(menuCard);
            }
            catch (Exception)
            {
                // log exception
            }
        }
    }
    return menuCards;
}
```

与可用于写入应用程序状态的 StoreState 方法不同，LoadState 方法用于读取应用程序状态。以下代码片段显示了 MainPage 中的 LoadState 方法。该方法在导航到页面时调用。在此，调用方法 ReadMenuCardsAsync 以获取 MenuCard 对象的集合。此集合被放入 ObservableCollection，然后放入视图模型中，以便使用菜单卡与 UI 进行数据绑定：

```csharp
protected override async void LoadState(Object navigationParameter,
    Dictionary<String, Object> pageState)
{
    var storage = new MenuCardStorage();
    MenuCardFactory.Instance.InitMenuCards(
        new ObservableCollection<MenuCard>(await storage.ReadMenuCardsAsync()));
    this.DefaultViewModel["Items"] = MenuCardFactory.Instance.Cards;
}
```

现在已实现读取和写入菜单卡，但图像尚未保存。

## 写入图像

写入图像需要一些特殊处理。使用示例应用程序时，用户可以上传用于菜单卡的图像。对于图像和视频，需要注意其大小。用户可以上传像素密度极高的图像，而这些图像在仅在屏幕上显示时并不真正需要。这里的问题是，使用的漫游文件夹可能与某些配额相关联；对于存储在云中的数据，费用基于存储的数据大小，并且在网络上传输较大的图像需要更多时间。考虑到这一点，您只想存储所需的图像大小。

使用 Windows 运行时，调整图像大小已是框架的一部分。BitmapDecoder 类可以处理图像大小调整，如以下示例中的方法 WriteImageAsync（代码文件 Storage/MemoCardImageStorage.cs）所示。图像通过 RandomAccessStream 参数接收。BitmapDecoder 访问接收到的图像流，在此可以读取像素高度和宽度。调整图像大小时，会执行一些计算以保持比例，新的宽度和高度被传递给 BitmapTransform 对象，然后在借助 StorageFile 对象保存图像时使用：

```csharp
public async Task WriteImageAsync(RandomAccessStream sourceStream,
    string filename)
{
    BitmapDecoder decoder = await BitmapDecoder.CreateAsync(sourceStream);
    uint scaledWidth = 0;
    uint scaledHeight = 0;
    if (decoder.PixelWidth > decoder.PixelHeight)
    {
        scaledWidth = 600;
        double relation = (double)decoder.PixelHeight / decoder.PixelWidth;
        scaledHeight = Convert.ToUInt32(relation * scaledWidth);
    }
    else
    {
        scaledHeight = 600;
        double relation = decoder.PixelWidth / decoder.PixelHeight;
        scaledWidth = Convert.ToUInt32(relation * scaledHeight);
    }
    var transform = new BitmapTransform()
    {
        ScaledWidth = scaledWidth, ScaledHeight = scaledHeight };
    PixelDataProvider pixelData = await decoder.GetPixelDataAsync(
    BitmapPixelFormat.Rgba8,
    BitmapAlphaMode.Straight,
    transform,
    ExifOrientationMode.RespectExifOrientation,
    ColorManagementMode.DoNotColorManage);
    var folder = ApplicationData.Current.RoamingFolder;
    StorageFile destinationFile = await folder.CreateFileAsync(filename);
    using (var destinationStream = await destinationFile.OpenAsync(
    FileAccessMode.ReadWrite))
    {
        BitmapEncoder encoder = await BitmapEncoder.CreateAsync(
        BitmapEncoder.PngEncoderId, destinationStream);
        encoder.SetPixelData(BitmapPixelFormat.Rgba8,
        BitmapAlphaMode.Premultiplied, scaledWidth, scaledHeight, 96, 96,
        pixelData.DetachPixelData());
        await encoder.FlushAsync();
    }
}
```

如前面章节中讨论的那样，应用程序包含一些示例数据。这为用户提供了良好的起点，并有助于演示如何使用应用程序。备忘录的预定义文本内容是通过代码创建的，用于填充菜单卡。图像存储在 Assets 文件夹中，与应用程序所需的徽标一起。首次启动应用程序时，将菜单卡和图像写入漫游文件夹很有用，这使得可以以与用户创建的内容相同的方式处理它们。

应用程序首次启动的实现定义在 App 类中的方法 InitSampleDataAsync 内（代码文件 App.xaml.cs）。该方法本身从同一类中的 OnLaunched 处理程序方法调用。该方法首先验证漫游文件夹是否为空。如果不为空，则菜单卡已经写入。方法 GetSampleMenuCards 返回填充了示例数据的菜单卡，包括指向 Assets 文件夹中图像的链接。这些图像可以使用 RandomAccessStreamReference 检索，创建此类对象可以通过 CreateFromUri 方法实现。CreateFromFile 和 CreateFromStream 是用于创建 RandomAccessStreamReference 对象的其他选项。使用 RandomAccessStreamReference 对象，调用方法 OpenReadAsync 以获取 Windows 运行时流。这是使用 WriteImageAsync 方法写入图像所需的流类型：

```csharp
private static async Task InitSampleDataAsync()
{
    var storage = new MenuCardStorage();
    var imageStorage = new MenuCardImageStorage();
    if (!await storage.IsRoamingFolderIsEmpty())
    {
        List<MenuCard> menuCards = MenuCardFactory.GetSampleMenuCards().ToList();
        foreach (var card in menuCards)
        {
            RandomAccessStreamReference streamRef =
                RandomAccessStreamReference.CreateFromUri(new Uri(card.ImagePath));
            using (RandomAccessStreamWithContentType stream =
                await streamRef.OpenReadAsync())
            {
                card.ImagePath = string.Format("{0}.png", Guid.NewGuid());
                await imageStorage.WriteImageAsync(stream, card.ImagePath);
            }
        }
    }
    await storage.WriteMenuCardsAsync(menuCards);
}
```

## 读取图像

与写入图像相比，读取图像是更简单的任务。在方法 ReadImageAsync（代码文件 MenuCard/Storage/MenuCardImageStorage.cs）中，首先打开一个文件以创建 IRandomAccessStreamWithContentType，并将此流传递给 BitmapImage。在读取图像完成之前返回图像，因为所有这些都异步发生。要获取成功或失败信息，可以向 ImageOpened 和 ImageFailed 事件添加事件处理程序。如果图像路径不正确或发生其他故障，这两个事件非常有帮助：

```csharp
public async Task<ImageSource> ReadImageAsync(string filename)
{
    StorageFolder folder = ApplicationData.Current.RoamingFolder;
    StorageFile file = await folder.CreateFileAsync(filename,
        CreationCollisionOption.OpenIfExists);
    var image = new BitmapImage();
    image.SetSource(await file.OpenReadAsync());
    image.ImageOpened += (sender, e) =>
```

