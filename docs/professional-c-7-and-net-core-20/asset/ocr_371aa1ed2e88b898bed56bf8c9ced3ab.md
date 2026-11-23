```
_httpClientWithMessageHandler ?? (_httpClientWithMessageHandler = new HttpClient(new SampleMessageHandler("error")));
```

The purpose of this handler type, SampleMessageHandler, is to take a string as a parameter and either display it in the console, or, if the message is “error,” set the response’s status code to Bad Request. If you create a class that derives from HttpClientHandler, you can override a few properties and the method SendAsync. SendAsync is typically overridden because the request to the server can be influenced. If the _displayMessage_ is set to “error,” an HttpResponseMessage with a bad request is returned. The method needs a Task returned. For the error case, asynchronous methods do not need to be called; that’s why the error is simply returned with Task.FromResult (code file HttpClientSample/SampleMessageHandler.cs):

```
public class SampleMessageHandler : HttpClientHandler
{
 private string _message;
 public SampleMessageHandler(string message) =>
 _message = message;
 protected override Task<HttpResponseMessage> SendAsync(
 HttpRequestMessage request, CancellationToken cancellationToken)
 {
 Console.WriteLine($"In SampleMessageHandler {{_message}}");
 if (_message == "error")
 {
 var response = new HttpResponseMessage(HttpStatusCode.BadRequest);
 return Task.FromResult<HttpResponseMessage>(response);
 }
 return base.SendAsync(request, cancellationToken);
 }
}
```

There are many reasons to add a custom handler. The handler pipeline is set so that multiple handlers can be added. Besides the default, there is the DelegatingHandler, which executes some code and then “delegates” the call back to the inner or next handler. The HttpClientHandler is the last handler in line and sends the request to the address. Figure 23-1 shows the pipeline. Each DelegatingHandler added would call the next or inner handler finally ending at the HttpClientHandler-based handler.

# Creating an HttpRequestMessage Using SendAsync

Behind the scenes, the GetAsync method of the HttpClient class invokes the SendAsync method. Instead of using the GetAsync method, you can also use the SendAsync method to send an HTTP request. With SendAsync you have even more control over defining the request. The constructor of the HttpRequestMessage class is overloaded to pass a value of the HttpMethod. The GetAsync method creates an HTTP request with httpMethod.Get. Using HttpMethod, you can not only send GET, POST, PUT, and DELETE requests but you can also send HEAD, OPTIONS, and TRACE. With the HttpRequestMessage object in place, you can invoke the SendAsync method with the HttpClient (code file HttpClientSample/HttpClientSamples.cs):

```
private async Task GetDataAdvancedAsync()
{
 var request = new HttpRequestMessage(HttpMethod.Get, NorthwindUrl);
 HttpResponseMessage response = await client.SendAsync(request);
 //...
```

![](bbox=[0.75, 0.45, 0.93, 0.9])