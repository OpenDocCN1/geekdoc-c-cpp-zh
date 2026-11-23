```
<BookChapter>,
<Id>3bb0bfd6-1af6-4ac-ba0d-3d6d743bf4df</Id>,
<Number>2</Number>,
<Title>Objects and Types</Title>,
<Pages>331</Pages>
</BookChapter>
<BookChapter>
<Id>3d3c122a-6be2-4b66-8b1b-9e1f3c10da74</Id>,
<Number>0</Number>,
<Title>.NET Application Architectures</Title>,
<Pages>35</Pages>
</BookChapter>
<BookChapter>
<Id>d74bfca1e-095e-4d11-9a63-ed2421cad912</Id>,
<Number>6</Number>,
<Title>Arrays</Title>,
<Pages>208</Pages>
</BookChapter>
<BookChapter>
<... more chapters ...>
</ArrayOfBookChapter>
```

# Sending POST Requests

Let's send new objects to the service using the HTTP POST request. The HTTP POST request works similarly to the GET request. This request creates a new object server side. The PostAsync method of the HttpClient class requires the object that is added with the second parameter. You use Json.NET's JsonConvert class to serialize the object to JSON. With a successful return, the Headers_Location property contains a link where the object can be retrieved again from the service. The response also contains a body with the object returned. When the object changed from the service, the Id property was filled in the service code on creating the object. This new information is returned by the PostAsync method after deserialization of the JSON code (code file Async BookServiceClient/App/Services/HttpClientService.cs):

```
public async Task<PostAsync> PostAsync(string requestUri, T item)
{
    if (requestUri is null) throw new ArgumentNullException(nameof(requestUri));
    if (item is null) throw new ArgumentNullException(nameof(item));
    if (_objectDisposed) throw new ObjectDisposedException(nameof(_httpClient));

    string json = JsonConvert.SerializeObject(item);
    StringContent content = new StringContent(json,
        Encoding.UTF8,
        "application/json");
    HttpResponseMessage resp = await _httpClient.PostAsync(requestUri, content);
    LoginInformation($"status from POST {resp.StatusCode}");
    resp.EnsureSuccessStatusCode();
    LoginInformation($"added object at {resp.Headers.Location}");
    string json = await resp.Content.ReadAsStringAsync();
    return JsonConvert.DeserializeObject<T>(json);
}
```

With the SampleRequest class, you can see the chapter that is added to the service. After invoking the PostAsync method of the BookClientClient, the returned Chapter contains the new identifier (code file Async BookServiceClient/SampleRequest.cs):

```
private static async Task AddChapterAsync()
{
    Console.WriteLine(nameof(AddChapterAsync));
    var client = new BookClientClient(Addresses.BaseAddress);
    BookClient chapter = new BookClient
    {
        Number = 34,
        Title = "ASP.NET Core Web API",
```