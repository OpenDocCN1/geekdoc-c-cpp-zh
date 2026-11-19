as well. With RMI there are two different ways to pass things: pass-by-value and pass-by-reference. Which happens depends on the type of the object being passed. Pass-by-value implies that the object is copied and the other machine gets its own copy that is independent of the first one. This happens for Serializable data and includes the standard types you are used to working with in Scala. Objects with a type that implements Remote are passed as a remote reference. Instead of getting a copy of the object, the remote machine gets an object that implements the remote interface and which has the ability to communicate calls across the network. Methods called on these objects go back to the original value. The fact that there is network communication involved means that they are much slower than calls on local objects.

If you try to pass a value that is not serializable or remote, you will get an exception. The reason for this should be fairly clear to you, RMI is utilizing object streams to perform communication. Only objects that can be serialized will go through those. So the discussion of how to make objects serializable in 22.4.3 is relevant when using RMI as well.

To help you see how this all goes together, we will write another chat application that uses RMI instead of making direct use of sockets. We will run through the steps from above and point out what code is written for each one. Before we can write it though, we need to figure out what we are writing. This chat application is going to be a bit different from the last one. In particular, it will have a GUI for the client. The GUI will include not only standard chat elements, but a list of everyone logged onto the server. The idea is that users can send private messages by selecting one or more users from the list when they do their chats. Only the selected users will get their messages.

Starting with step 1 from the RMI steps, we lay out the types we want to have remote access to and put in the methods that we need to be able to call remotely. We start with the server.

```
package scalabook.chat

import java.rmi._

trait RMIServer extends Remote {
  @throws(classOf[RemoteException]) def connect(client:RMClient):String
  @throws(classOf[RemoteException]) def disconnect(client:RMClient):Unit
  @throws(classOf[RemoteException]) def getClients:Seq[RMClient]
  @throws(classOf[RemoteException]) def publicMessage(client:RMClient,
    text:String):Unit
}
```

The fundamental structure is that we have a trait that extends java.rmi.Remote. Inside of that trait there are four methods that we want to be able to call on a server remotely. These allow the client to connect, disconnect, and get a list of the current clients. There is also a method called publicMessage that should be called whenever a client sends out message publicly. This allows the server to keep a brief history so that someone new logging in can see what has been discussed recently.

This code uses a new annotation that we have not seen before, @throws. This annotation allows us to specifically state exceptions that can be thrown by methods. It takes a single argument for the class of exception that might be thrown. This is not something that we have to do very often in Scala. The equivalent code is much more common in Java and in this case it is required for Scala because we need our code to work smoothly with the Java RMI libraries.

A second trait is set up for the methods that we want to be able to call remotely on the client. It looks like the following.