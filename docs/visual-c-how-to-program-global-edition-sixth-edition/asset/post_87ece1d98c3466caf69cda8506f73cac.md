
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

Fig. 23.4 | Invoking a web service asynchronously with class HttpClient. (Part 3 of 3.) [Photos used in this example ©Paul Deitel. All rights reserved]

As shown in the Fig. 23.4, you can type one or more tags (e.g., “pdietel flowers”) into the TextBox. When you click the Search Button, the application invokes the Flickr web service that searches for photos, which returns an XML document containing links to the first 500 (or fewer if there are not 500) results that match the tags you specify. We use LINQ to XML to parse the results and display a list of photo titles in a ListBox. When you select an image’s title in the ListBox, the app uses another asynchronous Task to download the full-size image from Flickr and display it in a PictureBox.

## 23.6.1 Using Class HttpClient to Invoke a Web Service

This app uses class HttpClient (namespace System.Net.Http) to interact with Flickr’s web service and retrieve photos that match the search tags. Line 21 creates the static HttpClient object flickrClient that used in this app to download data from Flickr. Class HttpClient is one of many .NET classes that support asynchronous programming with async and await. In searchButton_Click (lines 32–96), we use class HttpClient’s GetStringAsync method to start a new Task (line 65). When we create that Task, we assign it to instance variable flickrTask (declared in line 23) so that we can test whether the Task is still executing when the user initiates a new search.

> Software Engineering Observation 23.2
> An HttpClient object is typically declared static so it can be used by all of an app’s threads. According to the HttpClient documentation, a static HttpClient object can be used from multiple threads of execution.

## 23.6.2 Invoking the Flickr Web Service’s flickr.photos.search Method

Method searchButton_Click (lines 32–96) initiates the asynchronous Flickr search, so it’s declared as an async method. First, lines 35–51 check whether you started a search previously and, if so, whether that search has already completed (lines 34–35). If an existing search is still being performed, we display a dialog asking if you wish to cancel the search (lines 37–40). If you click No, the event handler simply returns. Otherwise, we call the HttpClient’s CancelPendingRequests method to terminate the search (line 49).

Lines 54–57 cancel the URL that invokes Flickr’s flickr.photos.search web-service method, which searches for photos, based on the provided parameters. You can learn more about this method’s parameters and the format of the URL for invoking the method at

https://www.flickr.com/services/api/flickr.photos.search.html

In this example, we specify values for the following flickr.photos.search parameters:

- api_key—Your Flickr API key. Remember that you must obtain your own key from https://www.flickr.com/services/apps/create/apply.
- tags—A comma-separated list of the tags for which to search. In our sample executions it was “pdietel flowers”. If the user separates the tags with spaces, the app replaces the spaces with commas.
- tag_mode—We use the all mode to get results that match all the tags specified in the search. You also can use any to get results that match one or more of the tags.
- per_page—The maximum number of results to return (up to 500). If this parameter is omitted, the default is 100.
- privacy_filter—1 indicates only publicly accessible photos should be returned.

Line 65 calls class HttpClient's GetStringAsync method, which uses the URL specified as the string argument to request information from a web server. Because this URL represents a call to a web-service method, calling GetStringAsync will invoke the Flickr web service to perform the request. GetStringAsync returns a Task<string> representing a promise to eventually return a string containing the search results. Line 68 then awaits the Task's result. At this point, if the Task is complete, method searchButton_Click's execution continues at line 71; otherwise, program control returns to method searchButton_Click's caller until the results are received. This allows the GUI thread of execution to handle other events, so the GUI remains responsive while the search is ongoing. Thus, you could decide to start a different search at any time (which cancels the original search in this app).

## 23.6.3 Processing the XML Response

When the Task completes, program control continues in method searchButton_Click at line 68 where the app begins processing the XML returned by the web service. A sample of the XML is shown in Fig. 23.5.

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

Fig. 23.5 | Sample XML response from the Flickr APIs.

### XML Elements and Attributes

XML represents data as elements, attributes and text. XML delimits elements with start tags and end tags. A start tag consists of the element name, possibly followed by attribute-Name=value pairs, all enclosed in angle brackets. For example, line 1 in the sample XML

```
<rsp stat="ok">
```

is the start tag for an rsp element containing the entire web-service response. This tag also contains the attribute stat (for "status")—the value "ok" indicates that the Flickr web-service request was successful. An end tag consists of the element name preceded by a forward slash (/) in angle brackets (for example, </rsp> in line 19, which denotes "end of response").
