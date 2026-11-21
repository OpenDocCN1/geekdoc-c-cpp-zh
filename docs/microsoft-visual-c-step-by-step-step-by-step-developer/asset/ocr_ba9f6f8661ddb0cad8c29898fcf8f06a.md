6. In the ViewModel class, add the following private fields directly above the constructor. In the statement that initializes the ServerUrl variable, replace the string https://yourwebservice.azurewebsites.net/ with the URL of your web service that you deployed in the previous exercise. (In my example case, the URL was https://adventureworksservice20210729160556.azurewebsites.net/.)

```
```csharp
public class ViewModel : INotifyPropertyChanged
{
    ...
    public Command LastCustomer { get; private set; }

    private const string ServerUrl = "https://yourwebservice.azurewebsites.net/";
    private int offset = 0;
    private int count = 0;
    private HttpClient client = null;
    private JsonSerializerOptions options = new()
    {
        PropertyNameCaseInsensitive = true
    };

    public ViewModel()
    {
        ...
    }
    ...
}
```
```

7. Add the following code to the end of the constructor:

```
```csharp
public ViewModel()
{
    ...
    this._client = new HttpClient();
    this._client.BaseAddress = new Uri(ServerUrl);
    this._client.DefaultRequestHeaders.Accept.Add(
        new MediaTypeWithQualityHeaderValue("application/json"));
}
```
```

These statements create and initialize a new HttpClient object. An application uses the HttpClient object type to send HTTP requests to a web service and obtain any response returned by the web service. You specify the address of the web service in the BaseAddress property, and indicate the type of data sent and received by setting the DefaultRequestHeaders property. In this application, you'll send and receive messages formatted as JSON strings.

8. Add the GetDataAsync method shown here to the ViewModel class, after the constructor:

```
```csharp
public async Task GetDataAsync(int offset, int count)
{
}
```
```