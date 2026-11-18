```
Console.WriteLine(reply);
}
break;
```

In here, we create a stream by calling the StreamAsync method on the hubConnection object. And then, we read from this stream.

We can complete our switch block by adding the following cases to it:

```
case "exit":
    running = false;
    break;
default:
    Console.WriteLine("Unknown action. Please try again.");
    break;
```

Now, we can test our SignalR client functionality by first launching our ASP.NET Core application that hosts the SignalR hub and then executing the following command to launch the newly added console application, replacing the base URL placeholder with the actual base URL of the Web application:

```
dotnet run -- {base URL}/messagehub
```

This concludes the overview of SignalR on .NET 7. Let us summarize what we have learned.

# # Conclusion

In this chapter, we had a look at how to build interactive Web applications by using SignalR on ASP.NET Core. We have learned how to enable it on the server-side in an ASP.NET Core app and what dependencies we need to install to enable it on the clients.

We have also learned that SignalR uses either of three mechanisms for communication, which can be configured. But regardless of the mechanism selected, the application code that uses SignalR will remain the same as the library abstracts away the specific implementations of its transport mechanisms.

We have also learned that any type of SignalR client is supported. There are some JavaScript libraries that will help you to build a SignalR client inside either a Web page or in a stand-alone Node.js application. But there are also .NET NuGet packages that can turn any .NET app into a SignalR client, including an in-browser Blazor WebAssembly app.