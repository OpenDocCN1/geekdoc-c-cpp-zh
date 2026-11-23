```
new Uri(baseUri, "Assets/Square44x44Logo.png"));
package.SetText(SimpleHtml));
package.SetHtmlFormat(HtmlFormatHelper.CreateHtmlFormat(books.ToHtml()));
}
```

In case you need the information when the sharing operation is completed—for example, to remove the data from the source application—the DataPackage class fires OperationCompleted and Destroyed events.

> NOTE Instead of offering text or HTML code, other methods, such as SetBitmap, SetRtf, and SetUri, make it possible to offer other data formats.

> NOTE In case you need to build the data for sharing using async methods within the ShareDataRequested method, you need to use a deferral to get the information when the data is available. This is like the page suspension mechanism shown earlier in this chapter. Using the Request property of the DataRequestedEventArgs type, you can invoke the GetDeferral method. This method returns a deferral of type DataRequestedDeferral. With this object, you can invoke the Complete method when the data is readily available.

Finally, the user interface for sharing needs to be shown. This enables the user to select the target app:

```
public void ShowShareUI()
{
    DataTransferManager.ShowShareUI();
}
```

Figure 36-3 shows the user interface after calling the ShowShareUI method of the DataTransferManager. Depending on what data format is offered and the apps that are installed, the corresponding apps are shown for selection. Starting with the Fall Creators Update of Windows 10 (build 16299), you not only see apps but also some of your contacts. When you select a contact, you can share the data directly with your contact, using apps that are used both by you and your contact to communicate.

![](bbox=[0.14, 0.62, 0.45, 0.94])

# FIGURE 36-3