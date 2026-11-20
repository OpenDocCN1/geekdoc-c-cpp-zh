# # Creating Network Server Applications

One popular form of network programming is creating client and server programs that work together to perform specific tasks. These programs communicate by sending information over the network. The format of this information is governed by a protocol, which is merely an agreement on the types of messages the clients and servers can send and receive.

A few hundred well-established protocols already exist for such things as sending e-mail and web pages, looking up DNS names, sharing files, and so on. For specialized networking applications, however, you may find yourself developing your own protocol to coordinate your clients and servers.

Each protocol usually has a unique port assigned to it. Port 80 is reserved for the HTTP protocol used to exchange web pages, for example, and port 25 is used for the standard Internet e-mail protocol known as SMTP (Simple Mail Transfer Protocol). If you end up creating your own protocol, you need to pick a port that doesn’t conflict with any of the known ports or with any ports that the users of your application may already be using for other purposes.

Client and server computers establish a connection on a port by means of a special object called a socket. In the following sections, I talk about two Java classes that are designed to work with sockets. Then you see an example of a simple server program and a client that’s designed to work with the server.

In this section, I look at two classes that are designed for communicating through sockets. The first, Socket, represents a basic socket object. The second, ServerSocket, is used to help servers establish socket connections with clients.

# ## The Socket class

The Socket class represents a socket connection between two programs. Although the programs can be running on the same computer, they don’t have to be. In fact, any two computers that are connected to the Internet can communicate via a socket. Table 2-2 lists the most commonly used constructors and methods of this class.

| Constructor | Description |
| :--- | :--- |
| Socket() | Creates an unconnected socket. |
| Socket(InetAddress address, int port) | Creates a socket and connects it to the specified address and port. |
| Socket(String host, int port) | Creates a socket and connects it to the specified host and port. |