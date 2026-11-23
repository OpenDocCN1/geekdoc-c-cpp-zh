The sample application to show the differences between the asynchronous patterns is a WPF application that makes use of types in a class library. The application is used to find images on the web using services from Bing and Flickr. The user can enter a search term to find images, and the search term is sent to Bing and Flickr services with a simple HTTP request.

The UI design from the Visual Studio designer is shown in Figure 13-1. On top of the screen is a text input field followed by several buttons that start the search or clear the result list. The left side below the control area contains a ListBox for displaying all the images found. On the right side is an Image control to display the image that is selected within the ListBox control in a version with a higher resolution.

![](bbox=[0.14, 0.25, 0.81, 0.46])

To understand the sample application we will start with the class library AsyncLib, which contains several helper classes. These classes are used by the WPF application.

The class SearchItemResult represents a single item from a result collection that is used to display the image together with a title and the source of the image. This class just defines simple properties: Title, Url, ThumbnailUrl, and Source. The property ThumbnailUrl is used to reference a thumbnail image, the Url property contains a link to a larger-size image. Title contains some text to describe the image. The base class of SearchItemResult is BindableBase. This base class just implements a notification mechanism by implementing the interface INotifyPropertyChanged that is used by WPF to make updates with data binding (code file AsyncLib/SearchItemResult.cs):

```
namespace Wrox.ProCSharp.Async
{
   public class SearchItemResult : BindableBase
   {
      private string title;
      public string Title
      {
         get { return title; }
         set { SetProperty(ref title, value); }
      }

      private string url;
      public string Url
      {
         get { return url; }
         set { SetProperty(ref url, value); }
      }
   }
}
```