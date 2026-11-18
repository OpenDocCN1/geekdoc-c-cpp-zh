This code will split a string into multiple messages by semicolon. Then, it will create a SignalR subset, which will represent our client-side stream. Then, by calling the send method on the connection object, we are getting a specific endpoint in the SignalR server hub to listen to the stream from the client. Thereafter, we put individual messages into the stream by calling the next method on the subject. And finally, once we are finished sending messages, we call the complete method on the subject to close the stream.

Next, we will insert the following code to trigger a stream from the server:

```
$('#btn-trigger-stream').click(function () {
    var numberOfJobs = parseInt($('#number-of-jobs').val(), 10);

    connection.stream("TriggerStream", numberOfJobs)
        .subscribe({
        next: (message) => $('#signalr-message-panel').
        prepend($('<div />').text(message))
        });
});
```

In this code, we are triggering a server-streaming endpoint on the SignalR hub by calling the stream method on the connection object. Then, we are calling the subscribe method to subscribe to the stream.

Once we have configured our SignalR connection and have added all appropriate event handlers, we can start our connection. In our case, we can just call the start function that we have created earlier:
start();

So, we have completed the overview of a JavaScript SignalR client. Next, we will build a .NET-based client.

# .NET client for SignalR

To demonstrate .NET SignalR client functionality, we will build a .NET console application. But the same principles can be applied to any other application type, even including Blazor WebAssembly.

We will create a console application project, which can be done by executing the following command in the CLI:

```
dotnet new console -o SignalRClient
```

Next, we will need to add a NuGet package to the project to enable the SignalR client functionality. This is the name of the package we need to install:

```
Microsoft.AspNetCore.SignalR.Client
```