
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

The class SearchInfo is another class used with data binding. The property SearchTerm contains the user input to search for images with that type. The List property returns a list of all found images represented with the SearchItemResult type (code file AsyncLib/SearchInfo.cs):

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

In the XAML code, a TextBox is used to enter the search term. This control is bound to the SearchTerm property of the SearchInfo type. Several Button controls are used to activate an event handler, e.g., the Sync button invokes the OnSearchSync method (code file AsyncPatterns/MainWindow.xaml):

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

The second part of the XAML code contains a ListBox. To have a special representation for the items in the ListBox, an ItemTemplate is used. Every item is represented with two TextBlock controls and one Image control. The ListBox is bound to the List property of the SearchInfo class, and properties of the item control are bound to properties of the SearchItemResult type:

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

Now let’s get into the BingRequest class. This class contains some information about how to make a request to the Bing service. The only property of this class returns a URL string that can be used to make a request for images. The request is comprised of the search term, a number of images that should be requested (Count), and a number of images to skip (Offset). With Bing, authentication is needed. The user ID is defined with the appid, and you need to provide credentials that authenticate your application. The object to use with this class is defined in the essentials.properties file that is included with the Bing Search API. At the time of this writing, up to 5000 transactions per month are free—this should be enough for running the sample application. Every search is one transaction. The link for the registration to the Bing Search API is https://datamarket.azure.com/dataset/bing/search. After registration you need to copy the application ID. After obtaining the application ID, add it to the BingRequest class.

After sending a request to Bing by using the created URL, Bing returns XML. The Parse method of the BingRequest class parses the XML and returns a collection of SearchItemResult objects (code file AsyncLib/BingRequest.cs):

> **NOTE** The Parse methods in the classes BingRequest and FlickrRequest make use of LINQ to XML. How to use LINQ to XML is covered in Chapter 34, “Manipulating XML.”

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

Both the BingRequest class and the FlickrRequest class implement the interface IImageRequest. This interface defines the properties SearchTerm and Url, and the method Parse, which enables easy iteration through both image service providers (code file AsyncLib/IImageRequest.cs):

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

The FlickrRequest class is very similar to BingRequest. It just creates a different URL to request an image with a search term, and has a different implementation of the Parse method, just as the returned XML from Flickr differs from the returned XML from Bing. As with Bing, to create an application ID for Flickr, you need to register with Flickr and request it: http://www.flickr.com/services/apps/create/apply/.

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
