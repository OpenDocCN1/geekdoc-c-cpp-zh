
If you do not have any of the preceding listed dependencies installed already, you can use the setup instruction provided in Chapter 1: Getting Familiar with .NET 7 Application Structure, which also provides a recap of C# fundamentals.

## SignalR overview

Since SignalR is a library that is inbuilt in ASP.NET Core, you do not need to install any NuGet packages to enable it. You can enable it by adding a few lines of code to the entry point of your program. But the functionality from the library will be available if you use any type of ASP.NET Core project template.

Although SignalR uses very intuitive language to get the client and server to communicate with each other, it does rely on some standard communication mechanisms internally. There are three mechanisms supported: WebSocket, server-sent events, and long-polling. But regardless of which of them is chosen, the client and the server code will remain the same. This code will be simpler compared to what it would have been if either of these mechanisms were implemented directly.

These mechanisms can be configured either on the client or the server. But the default fallback order is as follows:

- Use WebSocket if possible.
- If not possible to use WebSocket, use server-sent events.
- If neither WebSocket nor server-sent events are available, use long-polling.

In most cases, SignalR will just use WebSocket internally, as this is its default mechanism. But there are scenarios where the usage of WebSocket might not be possible due to network configuration. The same applies to server-sent events. Long-polling, however, is nothing more than a standard HTTP request. Therefore, anything that supports HTTP will support long-polling.

Let us now summarize what each of these transport mechanisms is.

### WebSocket

WebSocket is a protocol that works alongside HTTP. But unlike pure HTTP it opens a persistent duplex connection between the client and the server. Once established, the messages can flow each way.

This protocol is very efficient for two-way communication. The client-server handshake is only done once when the connection is being established. After this, there is only an occasional heartbeat message that flows through the network to check the connectivity status, which is only a couple of bytes in size.

Although the WebSocket protocol is efficient, there are some potential issues with it too. For example, there is a limit on concurrent connections. Plus, not every client type supports it. This is why it is not the only protocol supported by SignalR.

### Server-sent events

Server-sent events allow the client to subscribe to the server and receive events from it. First, the client would make a normal HTTP request to the server with Content-Type set to text/event-stream. The request does not just expect a single response. It keeps a response channel open, so it can keep receiving messages from the server.

The main reason why server-sent events are not as efficient as WebSocket is that it only works one way. If the client needs to send a message to the server, it will need to re-submit an HTTP request. While doing so, it will need to go through the full handshake, so there is more overhead involved.

But not all types of clients may be able to subscribe to server-sent events. This is why SignalR has one more transport mechanism available.

### Long-polling

Long-polling is the least efficient transport mechanism of those available in SignalR. But, it will work with any type of client that supports HTTP, as it is nothing more than a standard HTTP request that waits for the server to respond.

It is inefficient precisely because the client has to submit a new full HTTP request for every single message that it sends. On top of this, it will need to keep re-submitting a new request to listen to the next message from the server.

This completes the basic overview of SignalR. Now, we will create an ASP.NET Core application and will set up a server-side SignalR hub inside it.

## Creating SignalR Hub on the server

In our example, we will use a Razor Pages ASP.NET Core application. However, SignalR can work with any other ASP.NET Core application type.

We will create an application project called SignalRServer. To do so from the CLI, we could execute the following command:

```
dotnet new webapp -o SignalRServer
```

Once the project has been created, we can create a SignalR hub. SignalR hub is a class that inherits from the Hub class of Microsoft.AspNetCore.SignalR namespace. This is where you define the endpoints that clients can call.

To create our own Hub implementation, we will create the Hubs folder inside our project and add the MessageHub.cs file to it with the following content:

```
using Microsoft.AspNetCore.SignalR;
using System.Runtime.CompilerServices;

namespace SignalRServer.Hubs;

public class MessageHub : Hub
{
}
```

This provides the basic structure of our SignalR hub. Now, we will populate it with various endpoint methods to demonstrate its capabilities. Each endpoint method must be public. It can also take an arbitrary number of parameters or any JSON-serializable types, such as primitive C# data types and data classes.

The first endpoint method will be called BroadcastMessage. It will take a single string parameter. When triggered by a client, it will broadcast this message to all other connected clients by calling the SendAsync method on all properties of the Clients property of the Hub base class:

```
public async Task BroadcastMessage(string message)
{
    await Clients.All.SendAsync("ReceiveMessage", message);
}
```

What this will do is trigger the ReceiveMessage event on the connected clients, which is the first parameter of the SendAsync call. The other parameters are the parameters that go into that event on the client side.

Then, we can add an endpoint that will re-route the message to the connected clients other than the original client that has triggered the endpoint. This is done by using the Others property of the Clients:

```
public async Task SendToOthers(string message)
{
    await Clients.Others.SendAsync("ReceiveMessage", message);
}
```

If you want to use the SignalR hub in a request-response manner and get it to only send a message back to yourself, this can be achieved via the Caller property, as the following code demonstrates:

```csharp
public async Task SendToSelf(string message)
{
    await Clients.Caller.SendAsync("ReceiveMessage", message);
}
```

You can also send a message to a specific connected client. But to do so, you need to know its unique connection id, which is a GUID that gets auto-generated when a client connects. To obtain the connection id of the current client, you can access **Context.ConnectionId** property of the Hub base class. This is how it can be used to send a message to a specific client:

```csharp
public async Task SendToSpecificClient(string message, string clientId)
{
    await Clients.Client(clientId).SendAsync("ReceiveMessage", message);
}
```

It is also possible to send a message to multiple clients. To do so, you can use **Clients.Clients** method and pass a collection of client ids as the parameter. But an easier way to do so is to add clients to a group and just send a message to the group. The following method demonstrates how it can be done:

```csharp
public async Task SendToGroup(string message, string groupName)
{
    await Clients.Group(groupName).SendAsync("ReceiveMessage", message);
}
```

If the client that has triggered the endpoint happens to be in the group, we can use the **OthersInGroup** method to send the message to all other group members, excluding the calling client. The following method demonstrates how it can be done:

```csharp
public async Task SendToOthersInGroup(string message, string groupName)
{
    await Clients.OthersInGroup(groupName).SendAsync("ReceiveMessage", message);
}
```

So far, we have only covered singular messages. But, SignalR also supports streaming, both from the client to the server and vice versa. The following method, for example, demonstrates how we can read from a client stream. We just need to pass a collection of JSON-serializable objects that implements the **IAsyncEnumerable** interface. The code will be able to read from the stream until the stream gets closed by the client:
