# An introduction to client/server systems

In case you aren’t familiar with client/server systems, this topic introduces you to their essential hardware and software components. Then, the rest of this chapter presents additional information on these components and on how you can use them in database applications.

# The hardware components of a client/server system

Figure 17-1 presents the three hardware components of a client/server system: the clients, the network, and the server. The clients are usually the PCs that are already available on the desktops throughout a company. And the network is made up of the cabling, communication lines, network interface cards, hubs, routers, and other components that connect the clients and the server.

The server, commonly referred to as a database server, is a computer that has enough processor speed, internal memory (RAM), and disk storage to store the files and databases of the system and provide services to the clients of the system. This computer is usually a high-powered PC, but it can also be a midrange system like an IBM Power System or a Unix system, or even a mainframe system. When a system consists of networks, midrange systems, and mainframe systems, often spread throughout the country or world, it is commonly referred to as an enterprise system.

To back up the files of a client/server system, a server usually has a tape drive or some other form of offline storage. It often has one or more printers or specialized devices that can be shared by the users of the system. And it can provide programs or services like email that can be accessed by all the users of the system. In larger networks, however, features such as backup, printing, and email are provided by separate servers. That way, the database server can be dedicated to the task of handling database requests.

In a simple client/server system, the clients and the server are part of a local area network (LAN). However, two or more LANs that reside at separate geographical locations can be connected as part of a larger network such as a wide area network (WAN). In addition, individual systems or networks can be connected over the Internet.