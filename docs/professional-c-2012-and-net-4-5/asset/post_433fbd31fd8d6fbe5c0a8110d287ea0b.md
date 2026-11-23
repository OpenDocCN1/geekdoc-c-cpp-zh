
You could use P2P technology to prevent this web server collapse. Instead of sending the file directly from the server to all the clients, you send the file to just a few clients. A few of the remaining clients then download the file from the clients that already have it; a few more clients download it from those second-level clients; and so on. This process is made even faster by splitting the file into chunks and dividing these chunks among clients, some of whom download it directly from the server, and some whom download chunks from other clients. This is how file-sharing technologies such as BitTorrent work, as shown in Figure 46-3.

![](img/9fdff676649c44eb6299d9627f96c2c3_1488_0.png)

## P2P Architectural Challenges

You still need to solve problems in the file-sharing architecture discussed here. For a start, how do clients detect that other clients exist, and how do they locate chunks of the file that other clients might have? Also, how can you ensure optimal communication between clients that may be separated by entire continents?

Every client participating in a P2P network application must perform the following operations to overcome these problems:

- It must discover other clients.
- It must connect to other clients.
- It must communicate with other clients.

The discovery problem has two obvious solutions. You can either keep a list of the clients on the server so that clients can obtain this list and contact other clients (known as “peers”), or you can use an infrastructure (for example PNRP, covered in the section “Peer Name Resolution Protocol”) that enables clients to find each other directly. Most file-sharing systems use the “list on a server” solution by using servers known as trackers. Also, in file-sharing systems any client may act as a server, as shown in Figure 46-3, by declaring that it has a file available and registering it with a tracker. In fact, a pure P2P network doesn’t need servers, just peers.

The connection problem is a more subtle one and concerns the overall structure of the networks used by a P2P application. If you have one group of clients, all of which can communicate with one another, the topology of the connections between these clients can become extremely complex. You can often improve performance by having more than one group of clients, each of which consists of connections between clients in that group, but not to clients in other groups. If you can make these groups locale-based, you can get an additional performance boost because clients can communicate with each other with fewer hops between networked computers.

Communication is perhaps a problem of lesser importance because communication protocols such as TCP/IP are well established and can be reused here. There is, however, scope for improvement in both high-level technologies (for example, you can use WCF services and therefore all the functionality that WCF offers) and low-level protocols (such as multicast protocols to send data to multiple endpoints simultaneously).

Discovery, connection, and communication are central to any P2P implementation. The implementation you look at in this chapter is to use the System.Net.PeerToPeer types with PNM for discovery and PNRP for connection. As you see in subsequent sections, these technologies cover all three operations.

## P2P Terminology

In the previous sections you were introduced to the concept of a peer, which is how clients are referred to in a P2P network. The word client makes no sense in a P2P network because there is not necessarily a server to be a client of.

Groups of peers connected to each other are known by the interchangeable terms meshes, clouds, or graphs. A given group can be said to be well connected if at least one of the following statements applies:

- There is a connection path between every pair of peers so that every peer can connect to any other peer as required.
- There are a relatively small number of connections to traverse between any pair of peers.
- Removing a peer does not prevent other peers from connecting to each other.

This does not mean that every peer must connect to every other peer directly. If you analyze a network mathematically, you can find that peers need to connect only to a relatively small number of other peers for these conditions to be met.

Another P2P concept to be aware of is flooding. Flooding is the way in which a single piece of data may be propagated through a network to all peers, or querying other nodes in a network to locate a specific piece of data. In unstructured P2P networks this is a fairly random process to contact nearest neighbor peers, which in turn contact their nearest neighbors, and so on until every peer in the network is contacted. You can also create structured P2P networks so that there are well-defined pathways for queries and data flow among peers.

## P2P Solutions

When you have an infrastructure for P2P, you can start to develop not only improved versions of client-server applications, but also entirely new applications. P2P is particularly suited to the following classes of applications:

- Content distribution applications, including the file-sharing applications discussed earlier
- Collaboration applications, such as desktop sharing and shared whiteboard applications
- Multi-user communication applications that enable users to communicate and exchange data directly rather than through a server
- Distributed processing applications, as an alternative to supercomputing applications that process enormous amounts of data
- Web 2.0 applications that combine some or all the preceding points in dynamic, next-generation web applications

## PEER NAME RESOLUTION PROTOCOL (PNRP)

The Microsoft Windows Peer-To-Peer Networking platform is Microsoft’s implementation of P2P technology. It is part of Windows since Windows XP SP2. You can use the Peer Name Resolution Protocol (PNRP) to publish and resolve peer addresses. In this section you learn about this protocol.

You can use any protocol at your disposal to implement a P2P application, but if you work in a Microsoft Windows 8 environment (and if you’re reading this book you probably are) it makes sense to at least consider PNRP. In itself, PNRP doesn’t give you everything you need to create a P2P application. Rather, it is one of the underlying technologies that give you to resolve peer addresses. PNRP enables a client to register an endpoint (known as a *peer name*) that is automatically circulated among peers in a cloud. This peer name is encapsulated in a PNRP ID. A peer that discovers the PNRP ID can use PNRP to resolve it to the actual peer name and can then communicate directly with the associated client.

For example, you might define a peer name that represents a WCF service endpoint. You could use PNRP to register this peer name in a cloud as a PNRP ID. A peer running a suitable client application that uses a discovery mechanism that can identify peer names for the service you are exposing might then discover this PNRP ID. When discovered, the peer would use PNRP to locate the endpoint of the WCF service and then use that service.

> NOTE PNRP makes no assumptions about what a peer name actually represents. It is up to peers to decide how to use them when discovered. The information a peer receives from PNRP when resolving a PNRP ID includes the IPv6 (and usually also the IPv4) address of the publisher of the ID, along with a port number and optionally a small amount of additional data. Unless the peer knows what the peer name means, it is unlikely to do anything useful with this information.

## PNRP IDs

PNRP IDs are 256-bit identifiers. The low-order 128 bits can uniquely identify a particular peer, and the high-order 128 bits identify a peer name. The high-order 128 bits are a hashed combination of a hashed public key from the publishing peer and a string of up to 149 characters that identifies the peer name. The hashed public key (known as the *authority*) combined with this string (the *classifier*) are together referred to as the P2P ID. You can also use a value of 0 instead of a hashed public key, in which case the peer name is said to be *unsecured* (as opposed to *secured* names, which use a public key).

Figure 46-4 uses the structure of a PNRP ID.

![](img/9fdff676649c44eb6299d9627f96c2c3_1490_0.png)

FIGURE 46-4
