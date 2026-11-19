```
package scalabook.chat

import java.rmi._

trait RMIClient extends Remote {
  @throws(classOf[RemoteException]) def name:String
  @throws(classOf[RemoteException]) def message(sender:RMIClient, text:String):Unit
  @throws(classOf[RemoteException]) def clientUpdate(clients:Seq[RMIClient]):Unit
}
```

There are only three methods on the client. These get the name of the client, deliver a message to this client, and tell the client to update its list of clients logged into the server.

Looking at these two interfaces you might feel there is something missing, methods on the server for sending out public or private chats. In the last chat, when one person wrote a chat message, that was sent to the server as just a String, and the server figured out what to do with it then sent it to the various chat participants. This uses the standard client-server network application structure where all communication goes through the server. This worked well for sockets and made our life easier. However, it is not very efficient as the server becomes a significant bottleneck. What is more, if you really wanted your messages to be private, you lack some security because they all have to go through the server for processing. Basically, the server sees everything and does a lot of work sending out all the messages.

RMI makes it easy for us to deviate from the client-server structure and use more of a peer-to-peer approach. The clients won't just have a remote reference to the server, they will have remote references to all the other clients. This means that each client can call the message method on the other clients it wants messages to go to. This reduces pressure on the server and makes it less of a bottleneck. If we did not want to keep a history of what was being said on the server, chat traffic would not be sent to the server at all.

This next piece of code includes steps 2 and 3 for the server. Step 2 is in the class RMIServerImpl while step 3 is in the companion object.

```
package scalabook.chat

import java.rmi._
import scala.rmi.server.UnicastRemoteObject
import collection.mutable

class RMIServerImpl extends UnicastRemoteObject with RMIServer {
  private val clients = mutable.Buffer[RMIClient]()
  private var history = mutable.ListBuffer("Server Started\\n")

  @throws(classOf[RemoteException]) def connect(client:RMClient):String = {
    clients += client
    sendUpdate
    history.mkString("\\n")+"\\n"
  }

  @throws(classOf[RemoteException]) def disconnect(client:RMClient) {
    clients -= client
    sendUpdate
  }

  @throws(classOf[RemoteException]) def getClients:Seq[RMClient] = clients
```