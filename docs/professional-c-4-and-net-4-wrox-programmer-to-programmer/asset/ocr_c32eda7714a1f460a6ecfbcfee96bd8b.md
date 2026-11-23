# Activating Well-Known Objects

In the previous simple client example in the “A Simple Client Application” section, well-known objects have been activated. Here, you take a more detailed look at the activation sequence:

```
TcpClientChannel channel = new TcpClientChannel();
ChannelServices.RegisterChannel(channel);
Hello obj = (Hello)Activator.GetObject(typeof(Hello),
    "tcp://localhost:8086/Hi");
```

GetObject() is a static method of the class System.Activator that calls RemotingServices.Connect() to return a proxy object to the remote object. The first argument of this method specifies the type of the remote object. The proxy implements all public and protected methods and properties, so that the client can call these methods as it would do on the real object. The second argument is the URL to the remote object. Here, the string tcp://localhost:8086/Hi is used. tcp defines the protocol that is used, the hostname, and the port number is localhost:8086, and finally Hi is the URI of the object that is specified on the server with the method RemotingConfiguration.RegisterWellKnownServiceType().

Instead of using Activator.GetObject(), you can also use RemotingServices.Connect() directly:

```
Hello obj = (Hello)RemotingServices.Connect(typeof(Hello),
    "tcp://localhost:8086/Hi");
```

If you prefer to use the new operator to activate well-known remote objects, the remote object can be registered on the client using RemotingConfiguration.RegisterWellKnownClientType(). The arguments are similar: the type of the remote object and the URI. You don’t really create a new remote object, it returns a proxy similar to Activator.GetObject() instead. If the remote object is registered with a flag, WellKnownObjectMode.SingleCall, the rule always stays the same — the remote object is created with every method call:

```
RemotingConfiguration.RegisterWellKnownClientType(typeof(Hello),
    "tcp://localhost:8086/Hi");
Hello obj = new Hello();
```

# Activating Client-Activated Objects

Remote clients can hold state for a client. Activator.CreateInstance() creates a client-activated remote object. Using the Activator.GetObject() method, the remote object is created on a method call, and is destroyed when the method is finished. The object doesn’t hold state on the server. The situation is different with Activator.CreateInstance(). With the static CreateInstance() method an activation sequence is started to create the remote object. This object lives until the lease time is expired and a garbage collection occurs. The leasing mechanism is discussed later in the “Lifetime Management” section.

Some of the overloaded Activator.CreateInstance() methods can only be used to create local objects. To create remote objects a method is needed where it’s possible to pass activation attributes. One of these overloaded methods is used in the example. This method accepts two string parameters and an array of objects. The first parameter is the name of the assembly, and the second is the type of the remote object class. With the third parameter it is possible to pass arguments to the constructor of the remote object class. The channel and the object name are specified in the object array with the help of a UrlAttribute. To use the UrlAttribute class, the namespace System.Runtime.Remoting.Activation must be imported:

```
object[] attr = (new UrlAttribute("tcp://localhost:8086/HelloServer"));
ObjectHandle handle = Activator.CreateInstance(
    "RemoteHello", "Wrox.ProCSharp.Remoting.Hello", attr);
if (handle == null)
{
    Console.WriteLine("could not locate server");
    return;
}
Hello obj = (Hello)handle.Unwrap();
Console.WriteLine(obj.Greeting("Christian"));
```