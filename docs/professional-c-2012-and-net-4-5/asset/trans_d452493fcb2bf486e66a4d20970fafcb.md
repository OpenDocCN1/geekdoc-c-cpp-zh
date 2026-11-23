

```xml
</ObjectAnimationUsingKeyFrames>
</VisualState>
</VisualStateGroup>
</VisualStateManager.VisualStateGroups>
```

现在应用程序可以被对齐。结果如图 38-12 所示。

## 存储

让我们深入了解存储 API，读取和写入文件。典型的 Windows 8 应用在没有用户交互的情况下无法访问完整的文件系统。但是，有一些特定的目录，应用程序可以从中读取数据并向其中写入数据，还可以选择请求用户提供文件。请求用户提供文件是通过选择器（pickers）完成的，将在"选择器"部分讨论。不过，首先，本节将介绍文件系统，以及如何使用它进行编程。

示例应用程序需要读取和写入菜单卡，包括项目和图像。存储菜单文本信息和图像的功能是分开的，以便以后可以将图像和博客存储在 Windows Azure 存储中，并将文本信息存储在 SQL Azure 或 Windows Azure 表存储中。但是，这里使用的是本地存储。使用云解决方案时，本地存储可用于缓存。

## 定义数据协定

要存储的数据在 Storage 文件夹中定义为独立的类。这使得可以定义序列化所需的属性，而与用于将其绑定到 UI 元素的类独立。对于对象序列化，Windows 8 应用程序同时提供 XML 序列化程序和数据协定序列化程序。在本章中，序列化使用数据协定序列化程序。要使序列化正常工作，需要修饰 MenuCardData 类（代码文件 MenuCard/Storage/MenuCardData.cs）。使用此类，仅为序列化定义了 Title、Description 和 ImagePath 等简单属性，以及 MenuItemData 的集合。该类还通过实现接受 MenuCard 作为参数的构造函数和返回 MenuCard 的 ToMenuCard 方法，实现了与 MenuCard 类之间的轻松转换：

![](img/9fdff676649c44eb6299d9627f96c2c3_1257_0.png)

FIGURE 38-12

```csharp
using System.Collections.Generic;
using System.Runtime.Serialization;
using Wrox.Win8.DataModel;

namespace Wrox.Win8.Storage
{
    [DataContract(Name = "MenuCard")]
    public class MenuCardData
    {
        public MenuCardData() { }

        public MenuCardData(MenuCard menuCard)
        {
            this.Title = menuCard.Title;
            this.Description = menuCard.Description;
            this.ImagePath = menuCard.ImagePath;
            MenuItems = new List<MenuItemData>();
            foreach (var item in this.MenuItems)
            {
                MenuItems.Add(new MenuItemData(item));
            }
        }

        public MenuCard ToMenuCard()
        {
            var menuCard = new MenuCard
            {
                Title = this.Title,
                Description = this.Description,
                ImagePath = this.ImagePath
            };
            foreach (MenuItemData item in this.MenuItems)
            {
                menuCard.MenuItems.Add(item.ToMenuItem());
            }
            menuCard.ClearDirty();
            return menuCard;
        }

        [DataMember]
        public string Title { get; set; }
        [DataMember]
        public string Description { get; set; }
        [DataMember]
        public string ImagePath { get; set; }
        [DataMember]
        public List<MenuItemData> MenuItems { get; set; }
    }
}
```

MenuItemData 类（代码文件 MenuCard/Storage/MenuItemData.cs）表示菜单卡中的菜单项，同样需要数据协定属性：

```csharp
using System.Runtime.Serialization;
using Wrox.Win8.DataModel;

namespace Wrox.Win8.Storage
{
    [DataContract(Name = "MenuItem")]
    public class MenuItemData
    {
        public MenuItemData() { }
        public MenuItemData(MenuItem item)
        {
            if (item == null)
            {
                this.Text = item.Text;
                this.Price = item.Price;
            }
        }

        public MenuItem ToMenuItem()
        {
            return new MenuItem
            {
                Text = this.Text,
                Price = this.Price
            };
        }

        [DataMember]
        public string Text { get; set; }
        [DataMember]
        public double Price { get; set; }
    }
}
```

## 写入漫游数据

现在可以编写一个方法来写入 MenuCard 对象。有一些预定义的文件夹，应用程序可以将其数据写入其中。可以使用 ApplicationData 类访问这些文件夹。ApplicationData.Current 返回 ApplicationData 单例对象的实例。从那里可以访问 LocalFolder 和 RoamingFolder。LocalFolder 属性返回仅在本地系统上可用的应用程序特定文件夹；RoamingFolder 返回一个文件夹，（在数据本地写入后）数据将写入云服务，使用户能够在使用同一 Live 帐户的每个系统上访问此数据。

示例应用程序使用漫游文件夹，以便用户在所有 Windows 8 系统上都可以使用该数据。WriteMenuCardAsync 方法（代码文件 Storage/MenuCardStorage.cs）接收参数 menuCard 的 MenuCard，并在第一行访问漫游文件夹。接下来，确定 MenuCard 对象自上次写入以来是否包含任何更改。MenuCard 具有一个脏标志，每次属性更改时都会更改。通过在 StorageFolder 上调用 CreateFileAsync 方法来创建文件。文件名包含菜单卡的标题。使用 CreateFileAsync 方法的第二个参数，可以指定如果文件已存在应如何处理。可能的选项是引发异常或打开现有文件。这里只是覆盖现有文件。然后将打开的文件和菜单卡传递给 WriteMenuCardToFileAsync 方法：

```csharp
public async Task WriteMenuCardAsync(MenuCard menuCard)
{
    StorageFolder folder = ApplicationData.Current.RoamingFolder;

    if (menuCard.IsDirty)
    {
        StorageFile storageFile = await folder.CreateFileAsync(
            string.Format("MenuCards{0}.xml", menuCard.Title),
            CreationCollisionOption.ReplaceExisting);
        await WriteMenuCardToFileAsync(menuCard, storageFile);
        menuCard.ClearDirty();
    }
}
```

WriteMenuCardToFileAsync 方法最终借助数据协定序列化程序写入数据。StorageFile 类提供多种方法，这些方法返回用于读取和写入数据的流——例如，OpenAsync 返回 IRandomAccessStream，OpenTransactedWriteAsync 返回 StorageStreamTransaction。这些流都是 Windows 运行时流。对于数据协定序列化，需要 .NET 流。在 WindowsRuntimeStorageExtensions 类中定义的扩展方法 OpenStreamForWriteAsync 直接返回 .NET Stream。此方法返回的流会获取之前使用 DataContractSerializer 填充的 MemoryStream 的副本：

```csharp
public async Task WriteMenuCardToFileAsync(MenuCard menuCard,
    StorageFile storageFile)
{
    var menuCardData = new MenuCardData(menuCard);
    var knownTypes = new Type[]
    {
        typeof(MenuItemData)
    };
    var cardStream = new MemoryStream();
    var serializer = new DataContractSerializer(typeof(MenuCardData), knownTypes);
    serializer.WriteObject(cardStream, menuCardData);
    using (Stream fileStream = await storageFile.OpenStreamForWriteAsync())
    {
        cardStream.Seek(0, SeekOrigin.Begin);
        await cardStream.CopyToAsync(fileStream);
        await fileStream.FlushAsync();
    }
}
```

> 注意 使用 Windows 8 应用程序读取和写入 .NET 流与其他应用程序没有不同。有关 .NET 文件和流的更多信息，请参见第 24 章。

现在只需将保存菜单卡的代码与 UI 连接起来。保存发生的一个时间点是在 AddMenuCardPage 中创建新菜单卡时。离开页面时（例如，单击后退按钮），将调用 SaveState 方法（代码文件 MenuCard/AddMenuCardPage.xaml.cs）。SaveState 由基类 LayoutAwarePage 在离开页面的 OnNavigatedFrom 方法中调用。在此实现中，将从绑定到 UI 的信息创建一个新 MenuCard，然后调用 WriteMenuCardsAsync 将所有脏菜单卡写入漫游存储：

```csharp
protected async override void SaveState(Dictionary<String, Object> pageState)
{
    var mc = new MenuCard
    {
        Title = info.Title,
        Description = info.Description,
        Image = info.Image,
        ImagePath = info.ImageFileName
    };
    mc.SetDirty();
    MenuCardFactory.Instance.Cards.Add(mc);
    var storage = new MenuCardsStorage();
    await storage.WriteMenuCardsAsync(MenuCardFactory.Instance.Cards.ToList());
}
```

将数据写入存储后，下一步是再次读取它。

## 读取数据

要读取菜单卡，ReadMenuCardsAsync 方法（代码文件 MenuCard/Storage/MenuCardsStorage.cs）从漫游应用程序文件夹读取所有菜单卡文件，填充 MenuCard 对象，并返回列表。在读取所有文件之前，会从漫游文件夹创建 XML 文件列表。StorageFolder 类的 CreateFileQuery 方法可用于定义搜索文件的查询。此处定义的查询指定不使用索引器，仅读取此目录而不读取子目录，并搜索 XML 文件。使用 QueryOptions 类，还可以使用高级查询语法 (AQS) 通过关键字和属性搜索文件。查询返回的文件由

