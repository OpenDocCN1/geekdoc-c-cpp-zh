```
var response = await client.GetAsync(req.Url);
string resp = await response.Content.ReadAsStringAsync();

IEnumerable<SearchItemResult> images = req.Parse(resp);
foreach (var image in images)
{
    searchInfo.List.Add(image);
}
}
```

Parsing the XML string to could take a while. Because the parsing code is running in the UI thread, the UI thread cannot react to user requests at that time. To create a background task from synchronous functionality, Task.Run can be used. In the following example, Task.Run wraps the parsing of the XML string to return the SearchItemResult collection:

```
private async void OnTaskBasedAsyncPattern(object sender,
    RoutedEventArgs e)
{
    foreach (var req in GetSearchRequests())
    {
        var clientHandler = new HttpClientHandler
        {
            Credentials = req.Credentials
        };
        var client = new HttpClient(clientHandler);
        var response = await client.GetAsync(req.Url, cts.Token);
        string resp = await response.Content.ReadAsStringAsync();

        await Task.Run(() =>
        {
            IEnumerable<SearchItemResult> images = req.Parse(resp);
            foreach (var image in images)
            {
                searchInfo.List.Add(image);
            }
        });
    }
}
```

Because the method passed to the Task.Run method is running in a background thread, here we have the same problem as before referencing some UI code. One solution would be to just do req.Parse within the Task.Run method, and do the foreach loop outside of the task to add the result to the list in the UI thread. WPF with .NET 4.5 offers a better solution, however, that enables filling collections that are bound to the UI from a background thread. This extension only requires enabling the collections for synchronization using BindingOperations.EnableCollectionSynchronization, as shown in the following code snippet:

```
public partial class MainWindow : Window
{
    private SearchInfo searchInfo;
    private object lockList = new object();

    public MainWindow()
    {
        InitializeComponent();
        searchInfo = new SearchInfo();
        this.DataContext = searchInfo;

        BindingOperations.EnableCollectionSynchronization(
            searchInfo.List, lockList);
    }
}
```