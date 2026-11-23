```
Source = "Bing"
)).ToList();
}
}
```

Both the BingRequest class and the FlickrRequest class implement the interface IImageRequest. This interface defines the properties SearchTerm and Url, and the method Parse, which enables easy iteration through both image service providers (code file AsyncLib/IImageRequest.cs):

```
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

```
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