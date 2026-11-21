The key points in this code are as follows:

+   - The status of the ViewModel1 class is set to Busy. This action will cause the page to display the ProgressRing control.
+   - The GetAsync method of the client object sends an HTTP GET request to the web service. The request is sent to the api/customers endpoint. The offset and count parameters to the request are populated using the values provided to the GetDataAsync method.
+   - If the GetAsync method of the client object is successful, the data returned by the web service is deserialized from a JSON string into a collection of Customer objects.
+   - If the customers collection is currently null, then it is assigned this collection of Customer objects; otherwise, the data in this collection is appended to the customers collection.
+   - If an error occurs, the error message is assigned to the LastError property, which will be displayed on the page.
+   - In the finally block, the Busy status is reset (the ProgressRing control will disappear), and the record count is updated for display in the bottom app bar of the page.

+   10. Open the MainPage.xaml.cs file in the Code and Text Editor window.

+   11. Add the BatchSize constant shown next to the MainPage class. This value will be used to indicate how many rows should be retrieved at a time from the web service.

```
public sealed partial class MainPage : Page
{
    internal const int BatchSize = 100;
}
```

+   12. In the MainPage constructor, populate the ViewModel object by calling the GetDataAsync method. Set the offset parameter to 0 (to start at the beginning) and the count parameter to BatchSize.

```
public MainPage()
{
    ...
    ViewModel viewModel = new ViewModel();
    ...
    = viewModel.GetDataAsync(0, BatchSize);
    this.DataContext = viewModel;
}
```

+   13. On the Debug menu, select Start Debugging to build and run the application. When the application starts, you should momentarily see the ProgressRing control while the data is retrieved, and then the first customer should appear.

+   14. Select the buttons in the top app bar to move between customers. Notice that the count in the bottom app bar indicates which row you're positioned on.