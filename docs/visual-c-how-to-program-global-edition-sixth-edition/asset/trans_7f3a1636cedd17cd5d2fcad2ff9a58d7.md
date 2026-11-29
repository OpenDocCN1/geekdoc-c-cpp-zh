

```csharp
// Flickr's web service URL for searches
var flickrUrl = "https://api.flickr.com/services/rest/?method=" +
   $"&flickr.photos.search.api_key={KEY}" +
   $"&tags={inputTextBox.Text.Replace(" ", ",")}" +
   "&tag_mode=all&per_page=500&privacy_filter=1";

imagesListBox.DataSource = null; // remove prior data source
imagesListBox.Items.Clear(); // clear imagesListBox
pictureBox.Image = null; // clear pictureBox
imagesListBox.Items.Add("(Loading...)"); // display Loading...

// invoke Flickr web service to search Flickr with user's tags
flickrTask = FlickrClient.GetStringAsync(flickrUrl);

// await flickrTask then parse results with XDocument and LINQ
XDocument flickrXML = XDocument.Parse(await flickrTask);

// gather information on all photos
var flickrPhotos =
   from photo in flickrXML.Descendants("photo")
   let id = photo.Attribute("id").Value
   let title = photo.Attribute("title").Value
   let secret = photo.Attribute("secret").Value
   let server = photo.Attribute("server").Value
   let farm = photo.Attribute("farm").Value
   select new FlickrResult
   {
      Title = title,
      Url = $"https://farm{farm}.staticflickr.com/" +
         $"{server}/{id}_{secret}.jpg"
   };
imagesListBox.Items.Clear(); // clear imagesListBox

// set Listbox properties only if results were found
if (flickrPhotos.Any())
{
   imagesListBox.DataSource = flickrPhotos.ToList();
   imagesListBox.DisplayMember = "Title";
}
else // no matches were found
{
   imagesListBox.Items.Add("No matches");
}
}

// display selected image
private async void imagesListBox_SelectedIndexChanged(
   object sender, EventArgs e)
{
   if (imagesListBox.SelectedItem != null)
   {
      string selectedURL =
         ((FlickrResult) imagesListBox.SelectedItem).Url;

      // use HttpClient to get selected image's bytes asynchronously
      byte[] imageBytes =
         await flickrClient.GetByteArrayAsync(selectedURL);

      // display downloaded image in pictureBox
      MemoryStream memoryStream = new MemoryStream(imageBytes);
      pictureBox.Image = Image.FromStream(memoryStream);
   }
}
}
```

![](img/0bb58a0bf8cd9ce396869b1f2d921360_1000_0.png)

图 23.4 | 使用类 HttpClient 异步调用 Web 服务。（第 3 部分，共 3 部分。）[本示例中使用的照片 ©Paul Deitel。版权所有]

如图 23.4 所示，您可以在文本框（TextBox）中键入一个或多个标签（例如，“pdietel flowers”）。单击“搜索”按钮（Search Button）时，应用程序会调用 Flickr Web 服务来搜索照片，该服务将返回一个 XML 文档，其中包含与您指定的标签匹配的前 500 个（如果不足 500 个则更少）结果的链接。我们使用 LINQ to XML 解析结果，并在列表框（ListBox）中显示照片标题列表。当您在列表框中选择图像标题时，应用程序会使用另一个异步任务（Task）从 Flickr 下载全尺寸图像，并在图片框（PictureBox）中显示它。

## 23.6.1 使用类 HttpClient 调用 Web 服务

本应用程序使用类 HttpClient（命名空间 System.Net.Http）与 Flickr Web 服务交互，并检索与搜索标签匹配的照片。第 21 行创建了静态 HttpClient 对象 flickrClient，本应用程序使用该对象从 Flickr 下载数据。类 HttpClient 是支持使用 async 和 await 进行异步编程的许多 .NET 类之一。在 searchButton_Click（第 32–96 行）中，我们使用类 HttpClient 的 GetStringAsync 方法启动一个新任务（第 65 行）。创建该任务时，我们将其分配给实例变量 flickrTask（在第 23 行声明），以便在用户发起新搜索时测试该任务是否仍在执行。

> 软件工程观察 23.2
> HttpClient 对象通常声明为静态，以便应用程序的所有线程都可以使用它。根据 HttpClient 文档，静态 HttpClient 对象可以从多个执行线程中使用。

## 23.6.2 调用 Flickr Web 服务的 flickr.photos.search 方法

方法 searchButton_Click（第 32–96 行）发起异步 Flickr 搜索，因此将其声明为 async 方法。首先，第 35–51 行检查您之前是否已启动搜索，如果是，则检查该搜索是否已完成（第 34–35 行）。如果现有搜索仍在执行，我们会显示一个对话框，询问您是否要取消搜索（第 37–40 行）。如果您单击“否”，事件处理程序将直接返回。否则，我们调用 HttpClient 的 CancelPendingRequests 方法来终止搜索（第 49 行）。

第 54–57 行取消调用 Flickr 的 flickr.photos.search Web 服务方法的 URL，该方法根据提供的参数搜索照片。您可以在以下网址了解有关此方法参数以及调用该方法的 URL 格式的更多信息：

https://www.flickr.com/services/api/flickr.photos.search.html

在本示例中，我们为以下 flickr.photos.search 参数指定值：

- api_key—您的 Flickr API 密钥。请记住，您必须从 https://www.flickr.com/services/apps/create/apply 获取自己的密钥。
- tags—要搜索的标签的逗号分隔列表。在我们的示例执行中，它是“pdietel flowers”。如果用户使用空格分隔标签，应用程序会将空格替换为逗号。
- tag_mode—我们使用 all 模式来获取与搜索中指定的所有标签匹配的结果。您也可以使用 any 模式来获取与一个或多个标签匹配的结果。
- per_page—要返回的最大结果数（最多 500）。如果省略此参数，默认值为 100。
- privacy_filter—1 表示只应返回公开可访问的照片。

第 65 行调用类 HttpClient 的 GetStringAsync 方法，该方法使用指定为字符串参数的 URL 从 Web 服务器请求信息。由于此 URL 表示对 Web 服务方法的调用，调用 GetStringAsync 将调用 Flickr Web 服务来执行请求。GetStringAsync 返回一个 Task<string>，表示承诺最终返回包含搜索结果的字符串。第 68 行随后等待任务的结果。此时，如果任务已完成，方法 searchButton_Click 的执行将在第 71 行继续；否则，程序控制将返回到方法 searchButton_Click 的调用方，直到接收到结果。这允许 GUI 执行线程处理其他事件，因此在搜索进行期间 GUI 仍保持响应。因此，您可以随时决定启动不同的搜索（这将取消本应用程序中的原始搜索）。

## 23.6.3 处理 XML 响应

当任务完成时，程序控制在第 68 行的方法 searchButton_Click 中继续，应用程序开始处理 Web 服务返回的 XML。XML 示例如图 23.5 所示。

```
1 <rsp stat="ok">
2 <photos page="1" pages="1" perpage="500" total="5">
3 <photo id="4706145820" owner="88326688@N04" secret="404abab966"
4 server="8130" farm="9" title="fuchsiaflowers" ispublic="1"
5 isfriend="0" isfamily="0"/>
6 <photo id="8707026559" owner="88326688@N04" secret="97be93bb05"
7 server="8115" farm="9" title="redflowers" ispublic="1"
8 isfriend="0" isfamily="0"/>
9 <photo id="8707023603" owner="88326688@N04" secret="544d0533ef"
10 server="8263" farm="9" title="yellowflowers" ispublic="1"
11 isfriend="0" isfamily="0"/>
12 </photos>
13 </rsp>
```

图 23.5 | Flickr API 的示例 XML 响应。

### XML 元素和属性

XML 将数据表示为元素、属性和文本。XML 使用开始标记和结束标记来定义元素。开始标记由元素名称组成，后面可能跟着 attribute-Name=value 对，全部用尖括号括起来。例如，示例 XML 中的第 1 行

```
<rsp stat="ok">
```

是包含整个 Web 服务响应的 rsp 元素的开始标记。此标记还包含属性 stat（表示“状态”）—值“ok”表示 Flickr Web 服务请求成功。结束标记由元素名称组成，前面加上尖括号中的正斜杠（/）（例如，第 19 行中的 </rsp>，表示“响应结束”）。

