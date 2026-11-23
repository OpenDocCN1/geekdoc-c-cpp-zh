Take a look at an example. To see all the parts of event handling with .NET Remoting, create five classes: Server, Client, RemoteObject, EventSink, and StatusEventArgs. The dependencies of these classes are shown in Figure 54-5.

![](bbox=[0.09, 0.15, 0.58, 0.55])

FIGURE 54-5

The Server class is a remoting server such as the one you are already familiar with. The Server class will create a channel based on information from a configuration file and register the remote object that's implemented in the RemoteObject class in the remoting runtime. The remote object declares the arguments of a delegate and fires events in the registered handler functions. The argument that's passed to the handler function is of type StatusEventArgs. The class StatusEventArgs must be serializable so that it can be marshaled to the client.

The Client class represents the client application. This class creates an instance of the EventSink class and registers the StatusHandler() method of this class as a handler for the delegate in the remote object. EventSink must be remotable like the RemoteObject class, because this class will also be called across the network.

# Remote Object

The remote object class is implemented in the file RemoteObject.cs. The remote object class must be derived from MarshalByRefObject, as you already know from the previous examples. To enable the client to register an event handler that can be called from within the remote object, you have to declare an external function with the delegate keyword. Declare the delegate StatusEvent() with two arguments: the sender (so the client knows about the object that fired the event) and a variable of type StatusEventArgs. Into the argument class you can put all the additional information that you want to send to the client.