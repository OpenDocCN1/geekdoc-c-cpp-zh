
## Remote Objects

Remote objects are required for distributed computing. An object that should be called remotely from a different system must be derived from System.MarshalByRefObject. MarshalByRefObject objects are confined to the application domain in which they were created. This means that they are never passed across application domains, instead, a proxy object is used to access the remote object from another application domain. The other application domain can live inside the same process, in another process, or on another system.

A remote object has distributed identity. Because of this, a reference to the object can be passed to other clients, and they will still access the same object. The proxy knows about the identity of the remote object. The MarshalByRefObject class has, in addition to the inherited methods from the Object class, methods to initialize and to get the lifetime services. The lifetime services define how long the remote object lives. Lifetime services and leasing features are dealt with later in this chapter.

To see .NET Remoting in action, create a Class Library for the remote object. The class Hello derives from System.MarshalByRefObject. In a constructor message is written to the console that provides information about the object's lifetime. In addition, add the method Greeting() that will be called from the client.

To distinguish easily between the assembly and the class in the following sections, give them different names in the arguments of the method calls used. The name of the assembly is RemoteHello, and the class is named Hello:

```
using System;

namespace Wrox.ProCSharp.Remoting
{
    public class Hello : System.MarshalByRefObject
    {
        public Hello()
        {
            Console.WriteLine("Constructor called");
        }

        public string Greeting(string name)
        {
            Console.WriteLine("Greeting called");
            return "Hello, " + name;
        }
    }
}
```

code snippet RemoteHello/RemoteHello/Hello.cs

## A Simple Server Application

For the server, create a new C# console application called HelloServer. To use the TcpServerChannel class, you have to reference the System.Runtime.Remoting assembly. It's also required that you reference the RemoteHello assembly that was created earlier in the "Remote Objects" section.

In the Main() method, an object of type System.Runtime.Remoting.Channels.Tcp.TcpServerChannel is created with the port number 8086. This channel is registered with the System.Runtime.Remoting.Channels.ChannelServices class to make it available for remote objects. The remote object type is registered by calling the method RemotingConfiguration.RegisterWellKnownServiceType().

In the example, the URI type of the remote object class used by the client and a mode are specified. The mode WellKnownObjectMode.SingleCall means that a new instance is created for every method call; in the sample application no state is held in the remote object.

> .NET Remoting allows creating stateless and stateful remote objects. In the first example, well-known single-call objects that don't hold state are used. The other object type is called client-activated. Client-activated objects hold state. Later in this chapter, when looking at the object activation sequence, you learn more details about these differences and how these object types can be used.

After registration of the remote object, it is necessary to keep the server running until a key is pressed:

```
using System;
using System.Collections.Generic;
using System.Runtime.Remoting;
using System.Runtime.Remoting.Channels;
using System.Runtime.Remoting.Channels.Tcp;

namespace Wrox.ProCSharp.Remoting
{
   class Program
   {
      static void Main()
      {
         var channel = new TcpServerChannel(8086);
         ChannelServices.RegisterChannel(channel, true);
         RemotingConfiguration.RegisterWellKnownServiceType(
            typeof(Hello), "Hi*", WellKnownObjectMode.SingleCall);
         Console.WriteLine("Press return to exit");
         Console.ReadLine();
      }
   }
}
```

code snippet RemoteHello/HelloServer/Program.cs

## A Simple Client Application

The client is again a C# console application: HelloClient. With this project, you also have to reference the System.Runtime.Remoting assembly so that the TcpClientChannel class can be used. In addition, you have to reference the RemoteHello assembly. Although the object will be created on the remote server, the assembly is needed on the client for the proxy to read the type information during runtime.

In the client program, create a TcpClientChannel object that's registered in ChannelServices. For the TcpChannel, you can use the default constructor, so a free port is selected. Next, the Activator class is used to return a proxy to the remote object. The proxy is of type System.Runtime.Remoting.Proxies.__TransparentProxy. This object looks like the real object because it offers the same methods. The transparent proxy uses the real proxy to send messages to the channel:

```
using System;
using System.Runtime.Remoting.Channels;
using System.Runtime.Remoting.Channels.Tcp;

namespace Wrox.ProCSharp.Remoting
{
   class Program
   {

static void Main()
{
    Console.WriteLine("Press return after the server is started");
    Console.ReadLine();

    ChannelServices.RegisterChannel(new TcpClientChannel(), true);
    Hello obj = (Hello)Activator.GetObject(
        typeof(Hello),
        "tcp://localhost:8086/Hi");
    if (obj == null)
    {
        Console.WriteLine("could not locate server");
        return;
    }
    for (int i = 0; i < 5; i++)
    {
        Console.WriteLine(obj.Greeting("Stephanie"));
    }
}

```

> A proxy is an object used by the client application in place of the remote object. Proxies that are used in Chapter 55 have a similar functionality to the proxies in this chapter. The implementation of proxies for Web services and proxies for .NET Remoting is very different.

Now you can start the server and then the client. Within the client console, the text `Hello, Stephanie` appears five times. With your server console window you can see the output shown. With every method call a new instance gets created because the `WellKnownObjectMode.SingleCall` activation mode was selected:

- Press return to exit
- Connecting called
- Greeting called
- Constructor called
- Greeting called
- Constructor called
- Greeting called
- Constructor called
- Greeting called
- Constructor called
- Greeting called

## .NET REMOTING ARCHITECTURE

Now that you've seen a simple client and server application in action, let's take a look at the .NET Remoting architecture before we dive into the details. Based on the previously created program, you look at the architecture and the mechanisms for extensibility.

This section explores the following topics:

- The functionality of a channel and how a channel can be configured
- Formatters and how they are used
- The utility classes ChannelServices and RemotingConfiguration
- Different ways to activate remote objects, and how stateless and stateful objects can be used with .NET Remoting
- Functionality of message sinks
- How to pass objects by value and by reference.
- Lifetime management of stateful objects with .NET Remoting leasing mechanisms

## Channels

A channel is used to communicate between a .NET client and a server. .NET Framework 4 ships with channel classes that communicate using TCP, HTTP, or IPC. You can create custom channels for other protocols.

The HTTP channel uses the HTTP protocol for communication. Because firewalls usually have port 80 open so clients can access web servers, .NET Remoting Web services can listen to port 80 so they can easily be used by these clients.

It's also possible to use the TCP channel on the Internet, but here the firewalls must be configured so that clients can access a specified port that's used by the TCP channel. The TCP channel can be used to communicate more efficiently in an intranet environment compared to the HTTP channel.

The IPC channel is best for communication on a single system across different processes. It uses the Windows interprocess communication mechanism and thus is faster than the other channels.

Performing a method call on the remote object causes the client channel object to send a message to the remote channel object.

Both the server and the client application must create a channel. This code shows how a TcpServerChannel can be created on the server side:

```
using System.Runtime.Remoting.Channels.Tcp;

...

TcpServerChannel channel = new TcpServerChannel(8086);
```

The port on which the TCP socket is listening is specified in the constructor argument. The server channel must specify a well-known port, and the client must use this port when accessing the server. To create a TcpClientChannel on the client, however, it isn't necessary to specify a well-known port. The default constructor of TcpClientChannel chooses an available port, which is passed to the server at connection time so that the server can return data to the client.

Creating a new channel instance immediately switches the socket to the listening state, which can be verified by typing netstat -a at the command line.

> A very useful tool for testing to see what data is sent across the network is tcpTrace. tcpTrace can be downloaded from www.pocketssoap.com/tcptrace.

The HTTP channels can be used similarly to the TCP channels. You can specify the port where the server can create the listening socket.

A server can listen to multiple channels. This code creates and registers HTTP, TCP, and IPC channels:

```
var tcpChannel = new TcpServerChannel(8086);
var httpChannel = new HttpServerChannel(8085);
var ipcChannel = new IpcServerChannel("myIPCPort");

// register the channels
ChannelServices.RegisterChannel(tcpChannel, true);
ChannelServices.RegisterChannel(httpChannel, false);
ChannelServices.RegisterChannel(ipcChannel, true);
```
