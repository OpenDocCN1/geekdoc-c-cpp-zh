contains a certain amount of your data as well as protocol data with information such as where that data should go. Most network communication uses TCP, and we will follow along with that. The reason is that TCP is “safe”. You can think of TCP as being something like certified mail. When a TCP packet is sent out, it goes through the network until it reaches its destination. The receiver sends back a verification that it got the packet. If something is lost, TCP will try to resend it. If it fails too many times, the program sending the data will be notified with an error message. In Scala, that notification will come in the form of an exception.

UDP is more like standard mail and lacks the safety mechanisms of TCP. You put your information in a UDP packet and send it out and just hope it arrives. If you are on a good network, most of the packets will. However, UDP will not actually tell you if they do or do not. It is your responsibility as a program with to write the code in such a way that packets can be dropped and the program can deal with it. The advantage of UDP being “unsafe” is that it can be much faster. The system does not ever sit around waiting for verification that data got across, it just sends things out. This makes it the preferred protocol for things like games where the network speed can significantly impact user experience. It also places an extra development cost on game companies because effort does have to go into making the programs deal with dropped packets.

# ## 23.2 Sockets

Communication between machines is done through sockets. The program on one machine, often called the “server”, will wait for connections from the outside. programs running on other computers, called “clients”, then make a connection to the one that is waiting. In order to support multiple different types of connections, each computer has many “ports” in that sockets can connect to. The server specifies which port it will listen to and clients should connect to the appropriate port for the server they want to talk to.

# ## 23.2.1 TCP Sockets

The libraries for using sockets can be found in java.io.net. For TCP connections, the program on the server side creates a ServerSocket and gives it a port number to use. A call to accept on the ServerSocket will block until a connection is made. The accept method returns an instance of Socket. If you wanted to accept a single connection and do something with it, the code might look like this.

```
import java.net._

val ss = new ServerSocket(8000)
val serverSock = ss.accept()
// Stuff to communicate across serverSock
```

The counterpart to this code on the client side just uses the Socket class to make a connection to a remote computer. You pass in the machine to connect it and a port number like this.

```
val clientSocket = new Socket("localhost",8000)
// Stuff to communicate across clientSock
```