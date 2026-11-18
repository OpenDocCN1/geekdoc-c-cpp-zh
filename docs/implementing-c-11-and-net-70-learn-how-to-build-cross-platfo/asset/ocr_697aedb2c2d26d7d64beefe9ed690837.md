```
public async Task BroadcastStream(IAsyncEnumerable<string> stream)
{
    await foreach (var item in stream)
    {
        await Clients.Caller.SendAsync("$Server received {item}");
    }
}
```

With server-streaming, a client still needs to initiate the steam by sending a parametrized call to an appropriate endpoint. Then, we can just keep adding objects into the stream, as the following method demonstrates. These will be read from the stream by the client that triggered the endpoint.

```
public async IAsyncEnumerable<string> TriggerStream(
    int jobsToProcess,
    [EnumeratorCancellation]
    CancellationToken cancellationToken)
{
    for (var i = 0; i < jobsToProcess; i++)
    {
        cancellationToken.ThrowIfCancellationRequested();
        yield return $"*Job {i} processed successfully.*";
        await Task.Delay(1000, cancellationToken);
    }
}
```

SignalR hub also has some overridable methods that get triggered by events. For example, the OnConnectedAsync method gets triggered when a client connects. The following override example shows how the client can be added to a ConnectedClients group immediately after the connection:

```
public override async Task OnConnectedAsync()
{
    await Groups.AddToGroupAsync(Context.ConnectionId,
        "ConnectedClients");
    await base.OnConnectedAsync();
}
```

Likewise, you can override the OnDisconnectedAsync method, which gets triggered when a client disconnects. In the following example, we are removing the client from the ConnectedClients group when this happens: