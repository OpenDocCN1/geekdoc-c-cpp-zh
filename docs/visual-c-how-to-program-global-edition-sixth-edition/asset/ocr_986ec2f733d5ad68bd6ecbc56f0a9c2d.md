```
```csharp
// Flickr's web service URL for searches
var flickrUrl = "https://api.flickr.com/services/rest/?method=" +
   $"&flickr.photos.search.api_key={KEY}" +
   $"&tags={inputTextBox.Text.Replace(" ", ",")}" +
   "&tag_mode=all&per_page=500&privacy_filter=1}";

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
```
```