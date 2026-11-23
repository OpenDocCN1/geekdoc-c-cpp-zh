The AddressFamily is a large enumeration that offers many different networks. Examples are DECnet, which was released 1975 by Digital Equipment and used as main network communication between PDP-11 systems; Banyan VINES, which was used to connect client machines; and, of course, InternetWork for IP v4 and InternetWork v6 for IPv6. As mentioned previously, you can use sockets for a large number of networking protocols. The second parameter SocketType specifies the kind of socket. Examples are Stream for TCP, Dgram for UDP, or Raw for raw sockets. The third parameter is an enumeration for the ProtocolType. Examples are Tcp, Ucmp, Icmp, IPv6, and Raw. The settings you choose need to match. For example, using TCP with IPv6, the address family must be InterNetworkV6, the socket type Stream, and the protocol type Tcp. To create a UDP communication with IPv4, the address family needs to be set to InterNetwork, the socket type Dgram, and the protocol type Udp.

```
public static void Listener(int port)
{
    var listener = new Socket(AddressFamily.InterNetwork, SocketType.Stream,
        ProtocolType.Tcp);
    listener.ReceiveTimeout = 5000; // receive timeout 5 seconds
    listener.SendTimeout = 5000; // send timeout 5 seconds
}
```

The listener socket returned from the constructor is bound to an IP address and port numbers. With the sample code, the listener is bound to all local IPv4 addresses and the port number is specified with the argument. Calling the Listen method starts the listening mode of the socket. The socket can now accept incoming connection requests. Specifying the parameter with the Listen method defines the size of the backlog queue—how many clients can connect concurrently before the client connection is dealt with:

```
public static void Listener(int port)
{
    ...
    listener.Bind(new IPEndPoint(IPAddress.Any, port));
    listener.Listen(backlog: 15);
    Console.WriteLine("Listener started on port {0}");
}
```

Waiting for the client to connect happens in the Accept method of the Socket class. This method blocks the thread until a client connects. After a client connects, this method needs to be invoked again to fulfill requests of other clients; this is why this method is called within a while loop. For the listening, a separate task, which can be canceled from the calling thread, is started. The task to read and write using the socket happens that is bound to the client to read and write using SocketAsyncEventArgs. This method receives the Socket instance as state to the client to read and write:

```
public static void Listener(int port)
{
    ...
    var cts = new CancellationTokenSource();
    var tcs = new TaskFactory(TaskCreationOptions.LongRunning,
        TaskContinuationOptions.None);
    tcs.StartNew(() => // listener task
    {
        Console.WriteLine("listener task started");
        while (true)
        {
            if (cts.Token.IsCancellationRequested)
            {
                cts.Token.ThrowIfCancellationRequested();
                break;
            }
            Console.WriteLine("waiting for accept");
            Socket client = listener.Accept();
            if (client.Connected)
            {

```