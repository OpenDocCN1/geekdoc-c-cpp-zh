```
// ... continued
public static bool ServerSendEnabled()
{
    return (serverSocket == Socket.Connected
        && phase == Phase.Send);
}
```

```
// Parameter here, server can send different temperatures
[Action]
public static void ServerSend([Domain("Temperatures")] double datum)
{
    clientBuffer = datum;
    phase = Phase.ClientReceive;
}
```

```
// Domain for ServerSend parameter t
static Set<double> Temperatures()
{
    return new Set<double>(Temp2, Temp3);
}
```

```
public static bool ServerCloseConnectionEnabled()
{
    return (serverSocket == Socket.Connected);
}
```

```
[Action]
public static void ServerCloseConnection()
{
    serverSocket = Socket.Disconnected;
}
```

```
public static bool ServerCloseEnabled()
{
    return (serverSocket != Socket.None
        && serverSocket != Socket.Connected
        && serverSocket != Socket.Closed);
}
```

```
[Action]
public static void ServerClose()
{
    serverSocket = Socket.Closed;
}
```

```
// continued ...
```