

private string thumbnailUrl;
public string ThumbnailUrl
{
    get { return thumbnailUrl; }
    set { SetProperty(ref thumbnailUrl, value); }
}

private string source;
public string Source
{
    get { return source; }
    set { SetProperty(ref source, value); }
}
}

SearchInfo 类是另一个用于数据绑定的类。SearchTerm 属性包含用于搜索该类型图像的用户输入。List 属性返回一个包含所有找到的图像的列表，这些图像使用 SearchItemResult 类型表示（代码文件 AsyncLib/SearchInfo.cs）：

```csharp
using System.Collections.ObjectModel;
namespace Wrox.ProCSharp.Async
{
    public class SearchInfo : BindableBase
    {
        public SearchInfo()
        {
            list = new ObservableCollection<SearchItemResult>();
            List.CollectionChanged += delegate { OnPropertyChanged("List"); };
        }

        private string searchTerm;
        public string SearchTerm
        {
            get { return searchTerm; }
            set { SetProperty(ref searchTerm, value); }
        }

        private ObservableCollection<SearchItemResult> list;
        public ObservableCollection<SearchItemResult> List
        {
            get
            {
                return list;
            }
        }
    }
}
```

在 XAML 代码中，使用 TextBox 来输入搜索词。该控件绑定到 SearchInfo 类型的 SearchTerm 属性。多个 Button 控件用于激活事件处理程序，例如，Sync 按钮调用 OnSearchSync 方法（代码文件 AsyncPatterns/MainWindow.xaml）：

```xml
<StackPanel Orientation="Horizontal" Grid.Row="0">
    <StackPanel.LayoutTransform>
    <ScaleTransform ScaleX="2" ScaleY="2" />
    </StackPanel.LayoutTransform>
    <TextBox Text="{Binding SearchTerm}" Width="200" Margin="4" />
    <Button Click="OnClear_Click">Clear</Button>
    <Button Click="OnSearchSync_Click">Sync</Button>
    <Button Click="OnSearchAsync_Click">Async</Button>
    <Button Click="OnAsyncEventPattern">Async Event</Button>
    <Button Click="OnTaskBasedAsyncPattern">Task Based Async</Button>
</StackPanel>
```

XAML 代码的第二部分包含一个 ListBox。为了对 ListBox 中的项进行特殊表示，使用了 ItemTemplate。每个项由两个 TextBlock 控件和一个 Image 控件表示。ListBox 绑定到 SearchInfo 类的 List 属性，项控件的属性绑定到 SearchItemResult 类型的属性：

```xml
<Grid Grid.Row="1">
    <Grid.ColumnDefinitions>
        <ColumnDefinition Width="*" />
        <ColumnDefinition Width="3*" />
    </Grid.ColumnDefinitions>
    <Grid.RowDefinitions>
    <ListBox Grid.Row="0" Grid.ColumnSpan="2" ItemsSource="{Binding List}"
        IsSynchronizedWithCurrentItem="True"
        Background="Transparent">
        <ListBox.ItemTemplate>
            <DataTemplate>
                <DataTemplate>
                    <Grid>
                        <Grid.ColumnDefinitions>
                            <ColumnDefinition SharedSizeGroup="ItemTemplateGroup" />
                        </Grid.ColumnDefinitions>
                        <Grid.ColumnDefinitions>
                            <StackPanel HorizontalAlignment="Stretch" Orientation="Vertical"
                                Background="{Binding Thumbnail}">
                                <TextBlock Text="{Binding Source}" Foreground="White" />
                                <TextBlock Text="{Binding Title}" Foreground="White" />
                                <Image HorizontalAlignment="Center"
                                    Source="{Binding ThumbnailUrl}" Width="100" />
                            </StackPanel>
                        </Grid>
                    </DataTemplate>
                </ListBox.ItemTemplate>
            </ListBox>
        </Grid.RowDefinitions>
    </Grid>
```

现在让我们深入了解 BingRequest 类。此类包含有关如何向 Bing 服务发出请求的一些信息。此类的唯一属性返回一个 URL 字符串，可用于请求图像。请求由搜索词、应请求的图像数量（Count）以及要跳过的图像数量（Offset）组成。使用 Bing 时，需要身份验证。用户 ID 通过 appid 定义，并且需要提供用于验证应用程序的凭据。与该类一起使用的对象在随 Bing 搜索 API 提供的 essentials.properties 文件中定义。撰写本文时，每月最多 5000 次事务是免费的——这应该足以运行示例应用程序。每次搜索算作一次事务。Bing 搜索 API 的注册链接是 https://datamarket.azure.com/dataset/bing/search。注册后，需要复制应用程序 ID。获取应用程序 ID 后，将其添加到 BingRequest 类中。

使用创建的 URL 向 Bing 发送请求后，Bing 返回 XML。BingRequest 类的 Parse 方法解析 XML 并返回 SearchItemResult 对象的集合（代码文件 AsyncLib/BingRequest.cs）：

> **注意** BingRequest 类和 FlickrRequest 类中的 Parse 方法使用 LINQ to XML。有关如何使用 LINQ to XML 的内容在第 34 章“操作 XML”中介绍。

```csharp
using System.Collections.Generic;
using System.Linq;
using System.Net;
using System.Xml.Linq;

namespace Wrox.ProCSharp.Async
{
    public class BingRequest : IImageRequest
    {
        private const string AppId = "enter your Bing AppId here";

        public BingRequest()
        {
            Count = 50;
            Offset = 0;
        }
        private string searchTerm;
        public string SearchTerm
        {
            get { return searchTerm; }
            set { searchTerm = value; }
        }

        public ICredentials Credentials
        {
            get
            {
                return new NetworkCredential(AppId, AppId);
            }
        }

        public string Url
        {
            get
            {
                return string.Format("https://api.datamarket.azure.com/" +
                    "Data.ashx/Bing/Search/v1/Image?Query=%27{0}%27" +
                    "&$top={1}&$skip={2}&$format=Atom",
                    SearchTerm, Count, Offset);
            }
        }

        public int Count { get; set; }
        public int Offset { get; set; }

        public IEnumerable<SearchItemResult> Parse(string xml)
        {
            XElement respXml = XElement.Parse(xml);
            // XNamespace m = XNamespace.Get("http://www.w3.org/2005/Atom");
            XNamespace d = XNamespace.Get(
                "http://schemas.microsoft.com/ado/2007/08/dataservices");
            XNamespace m = XNamespace.Get(
                "http://schemas.microsoft.com/ado/2007/08/dataservices/metadata");
            return (from item in respXml.Descendants(m + "properties")
                    select new SearchItemResult
                    {
                        Title = new string(item.Element(d +
                            "Title").Value.Take(50).ToArray()),
                        Url = item.Element(d + "MediaUrl").Value,
                        ThumbnailUrl = item.Element(d + "Thumbnail").
                            Element(d + "MediaUrl").Value,
                        Source = "Bing"
                    }).ToList();
        }
    }
}
```

BingRequest 类和 FlickrRequest 类都实现了 IImageRequest 接口。该接口定义了 SearchTerm 和 Url 属性以及 Parse 方法，从而可以轻松遍历两个图像服务提供程序（代码文件 AsyncLib/IImageRequest.cs）：

```csharp
using System;
using System.Collections.Generic;
using System.Net;

namespace Wrox.ProCSharp.Async
{
   public interface IImageRequest
   {
      string SearchTerm { get; set; }
      string Url { get; }

      IEnumerable<SearchItemResult> Parse(string xml);
      ICredentials Credentials { get; }
   }
}
```

FlickrRequest 类与 BingRequest 类非常相似。它只是创建一个不同的 URL 来使用搜索词请求图像，并且对 Parse 方法有不同的实现，就像 Flickr 返回的 XML 与 Bing 返回的 XML 不同一样。与 Bing 类似，要为 Flickr 创建应用程序 ID，需要在 Flickr 上注册并申请：http://www.flickr.com/services/apps/create/apply/。

```csharp
using System.Collections.Generic;
using System.Linq;
using System.Xml.Linq;

namespace Wrox.ProCSharp.Async
{
   public class FlickrRequest : IImageRequest
   {
      private const string AppId = "Enter your Flickr AppId here";

      public FlickrRequest()
      {
         Count = 50;
         Page = 1;
      }

      private string searchTerm;

      public string SearchTerm
      {
         get { return searchTerm; }
         set { searchTerm = value; }
      }

      public string Url
      {
         get
```

