
With the client configuration, the capabilities of the network communication are defined. If the capabilities don't fulfill the server requirements, the communication fails. You can see protectionLevel and TokenImpersonationLevel configured in the following sample configuration.

protectionLevel can be set to the same options as you have seen with the server configuration file.

The TokenImpersonationLevel can be set to Anonymous, Identification, Impersonation, and Delegation. With the Anonymous value, the server cannot identify the user of the client. If the value is set to Identification, the server can find out the user identity of the server. If the server is configured with Impersonate set to true, the communication fails if the client is only configured with Anonymous or Identification. Setting TokenImpersonationLevel to Impersonation allows the server to impersonate the client. Setting TokenImpersonationLevel to Delegation allows the server to impersonate the client not only to access resources local on the server but also to use the user identification to access resources on other servers. Delegation is only possible if Kerberos is used for logging on the user, as is possible with Active Directory:

```
<channels>
  <channel ref="tcp"
    secure="true"
    protectionLevel="EncryptAndSign"
    tokenImpersonationLevel="Impersonation" />
</channels>
```

If you create the channel programmatically instead of using configuration files, you can define the security setting programmatically as well. A collection that contains all security settings can be passed to the constructor of the channel as shown. The collection class must implement the interface IDictionary, for example the generic Dictionary class or the Hashtable class:

```
var dict = new Dictionary<string, string>();
dict.Add("secure", "true");
var clientChannel = new TcpClientChannel(dict, null);
```

You can read more about security in Chapter 21.

## REMOTING AND EVENTS

Not only can the client invoke methods on the remote object across the network but the server can do the same — invoking methods in the client. For this, a mechanism that you already know from the basic language features is used: delegates and events.

In principle, the architecture is simple. The server has a remotable object that the client can call, and the client has a remotable object that the server can call:

- The remote object in the server must declare an external function (a delegate) with the signature of the method that the client will implement in a handler.
- The arguments that are passed with the handler function to the client must be marshalable, so all the data sent to the client must be serializable.
- The remote object must also declare an instance of the delegate function modified with the event keyword; the client will use this to register a handler.
- The client must create a sink object with a handler method that has the same signature as the delegate defined, and it has to register the sink object with the event in the remote object.

Take a look at an example. To see all the parts of event handling with .NET Remoting, create five classes: Server, Client, RemoteObject, EventSink, and StatusEventArgs. The dependencies of these classes are shown in Figure 54-5.

![](img/70ec1e507fa16a933b9a183760a019c9_1763_0.png)

FIGURE 54-5

The Server class is a remoting server such as the one you are already familiar with. The Server class will create a channel based on information from a configuration file and register the remote object that's implemented in the RemoteObject class in the remoting runtime. The remote object declares the arguments of a delegate and fires events in the registered handler functions. The argument that's passed to the handler function is of type StatusEventArgs. The class StatusEventArgs must be serializable so that it can be marshaled to the client.

The Client class represents the client application. This class creates an instance of the EventSink class and registers the StatusHandler() method of this class as a handler for the delegate in the remote object. EventSink must be remotable like the RemoteObject class, because this class will also be called across the network.

### Remote Object

The remote object class is implemented in the file RemoteObject.cs. The remote object class must be derived from MarshalByRefObject, as you already know from the previous examples. To enable the client to register an event handler that can be called from within the remote object, you have to declare an external function with the delegate keyword. Declare the delegate StatusEvent() with two arguments: the sender (so the client knows about the object that fired the event) and a variable of type StatusEventArgs. Into the argument class you can put all the additional information that you want to send to the client.

The method that will be implemented in the client has some strict requirements. It can only have input parameters — return types, ref, and out parameters are not allowed — and the argument types must be either [Serializable] or remotable (derived from MarshalByRefObject). These requirements are fulfilled by the parameters that are defined with the EventHandler<StatusEventArgs> delegate.

Within the RemoteObject class, declare an event name Status of type EventHandler<StatusEventArgs>. The client must add an event handler to the Status event to receive status information from the remote object:

```
public class RemoteObject : MarshalByRefObject
{
    public RemoteObject()
    {
        Console.WriteLine("*RemoteObject constructor called*");
    }
    public event EventHandler<StatusEventArgs> Status;
}
```

The LongWorking() method checks whether an event handler is registered before the event is fired by calling Status(this, e). To verify that the event is fired asynchronously, fire an event at the start of the method before doing the Thread.Sleep() and after the sleep:

```
public void LongWorking(int ms)
{
    Console.WriteLine("RemoteObject: LongWorking() Started");
    StatusEventArgs e = new StatusEventArgs(
        "Message for Client: LongWorking() Started");
    // fire event
    if (Status != null)
    {
        Console.WriteLine("RemoteObject: Firing Starting Event");
        Status(this, e);
    }
    System.Threading.Thread.Sleep(ms);
    e.Message = "Message for Client: LongWorking() Ending";
    // fire ending event
    if (Status != null)
    {
        Console.WriteLine("RemoteObject: Firing Ending Event");
        Status(this, e);
    }
    Console.WriteLine("RemoteObject: LongWorking() Ending");
}
```

### Event Arguments

As you've seen in the RemoteObject class, the class StatusEventArgs is used as an argument for the delegate. With the Serializable attribute an instance of this class can be transferred from the server to the client. Here is a simple property of type string to send a message to the client:

```
[Serializable]
public class StatusEventArgs : EventArgs
{
    public StatusEventArgs(string message)
    {
        this.Message = message;
    }
    public string Message { get; set; }
}
```

### Server

The server is implemented within a console application. With RemotingConfiguration.Configure(), the configuration file is read and thus the channel and remote objects are set up. With the Console.ReadLine() the server waits until the user stops the application:

```
using System;
using System.Runtime.Remoting;
namespace Wrox.ProCSharp.Remoting
{
    class Server
    {
        static void Main()
        {
            RemotingConfiguration.Configure("Server.exe.config", true);
            Console.WriteLine("press return to exit");
            Console.ReadLine();
        }
    }
}
```

code snippet RemotingAndEvents/RemoteServer/Program.cs

### Server Configuration File

The server configuration file, Server.exe.config, is also created as already discussed. There is just one important point: the remote object must keep state for the client because the client at first registers the event handler and calls the remote method afterward. You cannot use single-call objects with events, so the RemoteObject class is configured as a client-activated type. Also, to support delegates, you have to enable full serialization by specifying the typeFilterLevel attribute with the <provider> element:

```
<configuration>
    <system.runtime.remoting>
        <application name="CallbackSample">
            <service>
                <activated type="Wrox.ProCSharp.Remoting.RemoteObject,
                    RemoteObject" />
            </service>
            <channels>
                <channel ref="tcp" port="6791">
                    <serverProviders>
                        <provider ref="binary" typeFilterLevel="Full" />
                    </serverProviders>
                </channel>
            </channels>
        </application>
    </system.runtime.remoting>
</configuration>
```

code snippet RemotingAndEvents/RemoteServer/app.config

### Event Sink

An event sink library is required for use by the client and is invoked by the server. The event sink implements the handler StatusHandler() that's defined with the delegate. As previously noted, the method
