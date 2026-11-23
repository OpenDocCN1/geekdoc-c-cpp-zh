+   - Generics
+   - Operators and Casts
+   - Iterators
+   - Delegates, Lambdas, and Events

The method ReadChapterAsync shows the GET request to retrieve a single chapter. With this, the identifier of a chapter is added to the URI string (code file Async/BookServiceClientApp/SampleRequest.cs):

```
```csharp
public async Task ReadChapterAsync()
{
    Console.WriteLine(nameof(ReadChapterAsync));
    var chapters = await client.GetAllAsync(urlService.BooksApi);
    Guid id = chapters.First().Id;
    BookChapter chapter = await client.GetAsync(Addresses.BooksApi + id);
    Console.WriteLine($"chapter.Number} {chapter.Title}");
    Console.WriteLine();
}
```
```

The result of the ReadChapterAsync method is shown here. It shows the OK status two times because the first time this method retrieves all the chapters before sending a request for a single chapter:

```
Info: BookServiceClientApp.Services.BookChapterClientService[0]
    HttpClientService.GetInternalAsync: status from GET OK
Info : .NET Application Architectures
    : BookServiceClientApp.Services.BookChapterClientService[0]
    HttpClientService.GetInternalAsync: status from GET OK
```

What if a GET request is sent with a nonexistent chapter identifier? How to deal with this is shown in the method ReadNotExistingChapterAsync. Calling the GetAsync method is like the previous code snippet, but an identifier that does not exist is added to the URI. Remember from the implementation of the HttpClientHelper class, the GetAsync method of the HttpClient class does not throw an exception. However, the EnsureSuccessStatusCode does. This exception is caught with a catch to the HttpRequestException type. Here, an exception filter is also used to only handle exception code 404 (not found) (code file Async/BookServiceClientApp/SampleRequest.cs):

```
```csharp
private async Task ReadNotExistingChapterAsync()
{
    Console.WriteLine(nameof(ReadNotExistingChapterAsync));
    string requestedIdentifier = Guid.NewGuid().ToString();
    try
    {
        BookChapter chapter = await client.GetAsync(
            Addresses.BooksApi + requestedIdentifier).ToString();
        Console.WriteLine($" {chapter.Number} {chapter.Title}");
    }
    catch (HttpRequestException ex) when (ex.Message.Contains("404"))
    {
        Console.WriteLine($"book chapter with the identifier " +
            $"{requestedIdentifier} not found'");
    }
    Console.WriteLine();
}
```
```

> NOTE Handling exceptions and using exception filters is discussed in Chapter 14, "Errors and Exceptions."