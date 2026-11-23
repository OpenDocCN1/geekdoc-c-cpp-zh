The first line of the request is a session-identifier prefixed by ID. This needs to be sent with every request except the HELO request. This is used as a state identifier.

All the constants of the protocol are defined in the static class CustomProtocol (code file TcpServer/CustomProtocol.cs):

```
public static class CustomProtocol
{
    public const string SESSIONID = "ID";
    public const string COMMANDHELO = "HELO";
    public const string COMMANDINIT = "INIT";
    public const string COMMANDREV = "REV";
    public const string COMMANDBYE = "BYE";
    public const string COMMANDGET = "GET";
    public const string COMMANDSET = "SET";
    public const string COMMANDGETLIST = "GETLIST";
    public const string STATUSOK = "OK";
    public const string STATUSCLOSED = "CLOSED";
    public const string STATUSINVALID = "INV";
    public const string STATUSUNKNOWN = "UNK";
    public const string STATUSNOTFOUND = "NOTFOUND";
    public const string STATUSNOTINITED = "NOTINIT";
    public const string SEPARATOR = ":";
    public static readonly TimeSpan SessionTimeout = TimeSpan.FromMinutes(2);
}
```

The Run method (which is invoked from the Main method) starts a timer that cleans up all the session state every minute. The major functionality of the run method is the start of the server by invoking the method RunServerAsync (code file TcpServer/Program.cs):

```
static void Main()
{
    var p = new Program();
    p.Run();
}

public void Run()
{
    using (var timer = new Timer(TimerSessionCleanup, null,
        TimeSpan.FromMinutes(1), TimeSpan.FromMinutes(1)))
    {
        RunServerAsync().Wait();
    }
}
```

The most important part of the server regarding the TcpListener class is in the method RunServerAsync. The TcpListener is instantiated using the constructor the IP address and port number where the listener can be accessed. Calling the Start method, the listener starts listening for client connections. The AcceptTcpClientAsync waits until a client connects. As soon as a client is connected, a TcpClient instance is returned that allows communication with the client. This instance is passed to the RunClientRequest method, where the request is dealt with.

```
private async Task RunServerAsync()
{
    try
    {
        var listener = new TcpListener(IPAddress.Any, portNumber);
        Console.WriteLine("*Listener started at port {0}", portNumber);
        listener.Start();
        while (true)
        {
            Console.WriteLine("*waiting for client...*");
            TcpClient client = await listener.AcceptTcpClientAsync();
        }
    }
}
```