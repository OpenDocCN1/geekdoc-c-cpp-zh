```
new XElement("head",
    new XElement("td", "Text"),
    new XElement("td", "Price"),
    new XElement("select", new []
    {
        new XElement("tr",
            new XElement("td", mi.Text),
            new XElement("td", mi.Price.ToString("C"))).ToString();
    })
}
```

NOTE LINQ to XML is covered in Chapter 34.

Sharing will be offered from the Menu Card when the Menu items page is opened--to share a single menu card. For better reuse, the sharing code is put into the class SharingContract (code file Contracts\SharingContract.cs). The heart of sharing data is the DataTransferManager. In the constructor of the SharingContract the DataTransferManager for the current view is remembered with the manager variable, and an event handler to the DataRequested event is added. Sharing is possible as soon as an event handler is added to the DataRequested event. When the user invokes the Share charm--thereby invoking the method OnMenuRequested. With the implementation of this method, the DataPackage is filled with data used for sharing. Finally, HTML data is shared by invoking the method SetHtmlFormat. This makes HTML code available for other applications. With HTML, the sharing facility requires some header information with size information. This can be easily created with the HtmlFormatHelper class, as shown here. Calling other methods like SetBitmap, SetRtf, and SetUri enable offering other data.

```
using System;
using Windows.ApplicationModel.DataTransfer;
using Windows.Storage.Streams;
using Wrox.Win8.DataModel;

namespace Wrox.Win8.Contracts
{
    public class SharingContract : IDisposable
    {
        private MenuCard card;
        DataTransferManager manager;

        public void ShareMenuCard(MenuCard card)
        {
            this.card = card;
            manager = DataTransferManager.GetForCurrentView();
            manager.DataRequested += OnMenuCardRequested;
        }

        private void OnMenuCardRequested(DataTransferManager sender,
            DataRequestedEventArgs args)
        {
            Uri baseUri = new Uri("ms-appx:///");
            DataPackage package = args.Request.Data;
            package.Properties.Title = string.Format("MENU card {0}", card.Title);
            if (card.Description != null)
            {
                package.Properties.Description = card.Description;
                package.Properties.Thumbnail = RandomAccessStreamReference.CreateFromUri(
                    new Uri(baseUri, "Assets/Logo.png"));
            }
            package.SetHtmlFormat(HtmlFormatHelper.CreateHtmlFormat(
                card.GetHtmlContent()));
        }
    }
}
```