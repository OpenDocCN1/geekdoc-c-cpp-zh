
to manage the user interface (UI) as well as the data validation part of the application. Also, many client processes are designed to execute business logic, partly or fully, on the client side, before forwarding the request to the server process. The client process gathers the data from the user through local resources such as the monitor, keyboard, mouse, track-pad, and so on, on the client system. A client process may use a text-based user interface or a graphic-based user interface (GUI).

An enterprise supports a number of clients, and a client can connect to multiple servers for meeting specific business requirements in a LAN, WAN, or MAN environment.

### 1.1.2.3 Client/Server Architecture

In its simplest manifestation, the client/server architecture represents a server system networked with a number of client systems, as shown in Figure 1.2. A server receives requests from these client processes, and after suitably processing the request for appropriate business logic and data access logic, the server process responds. In a more complicated environment, large enterprises could support many server systems connected to many client systems, in LAN/WAN/MAN scenarios.

Client/server architecture can be considered a paradigm change in the history of evolution of information technology. Even in the present-day context, client/server concepts are very relevant in understanding the business needs of enterprises.

The appearance of personal computers (PC) in the mid-1980s heralded a revolution in the history of client/server architecture, as the low-cost PCs were quite attractive for SMBs as client systems and minicomputers provided an excellent server medium for the client/server environment for these SMBs.

## 1.1.3 Distributed Computing Architecture

The distributed architectures enable multiple computers to be networked and services to be deployed in a distributed fashion. They are a natural and logical progression to client/server architectures.

![](img/4d951c3c967f8c3f7a0523f47e4e9ee6_32_0.png)

Figure 1.2 Client/server architecture.

Unlike the client/server environment, distributed architectures were designed to accommodate a large number of systems in the network. The OS on these systems provided basic services such as resource sharing, printing, terminal, and file transfer. System network architecture (SNA) from IBM, distributed network architecture (DNA) from DEC, and so on, are some examples of distributed architectures.

Although the architecture proposed by individual vendors worked fine in isolation, it had serious issues when the enterprises needed to integrate two or more such networks. It was very important for the enterprises that these networks communicate properly as most of the enterprises had deployed applications on systems from multiple vendors. This led to the movement toward open systems and saw the emergence of communication protocols such as transport communication protocol (TCP)/Internet protocol (IP) TCP/IP.

The growth of distributed architecture entailed four important aspects with respect to applications and services:

- 1. Remote procedure calls
- 2. Remote database access
- 3. Distributed transaction processing
- 4. Messaging

Remote procedure call (RPC) is a programming model for the distributed environment, and this model facilitates services development on the distributed network. Likewise, remote database access enables database access on remote systems. Distributed transaction processing enables applications to execute in a transaction environment so that the services are delivered in a reliable manner. Messaging is the asynchronous mode of communication, which is very helpful in implementing a powerful integration among distributed networks.

Because RPC and messaging represent powerful mechanisms with the help of which integration among different vendor network can be brought about, it would be worthwhile to look into a few more aspects of these two mechanisms. The next two sections discuss in some detail how the RPC as well as messaging help in the development of services on the distributed architecture.

### 1.1.3.1 Remote Procedure Call

RPC was proposed by Birrel and Nelson sometime in the mid-1980s and standardized by Schroeder and Burrows in the late 1980s. RPC enabled systems to communicate in a distributed architecture environment. Figure 1.3 provides a graphical description of how the RPC model works in the distributed environment. Different vendors have implemented RPC in different fashions.

For example, Microsoft, OMG, and Sun Microsystems have implemented RPC in different ways. The following subsection presents concise information on these three implementations.

- Microsoft introduced Component Object Model (COM) sometime in the mid-1990s. COM is a technology with the help of which software components could be developed for integrating applications on the network. To build these components, one must adhere to the specification so that the components can operate interoperably. Distributed COM (DCOM), introduced sometime in the late 1990s, enabled interaction among network-based components. DCOM is built on object RPC layer, which in turn is on top of DEC RPC to support remote object communication. Object Linking and Embedding (OLE), ActiveX, and Microsoft Transaction Server (MTS) are the advanced technologies from Microsoft that are built on top of COM and DCOM.

![](img/4d951c3c967f8c3f7a0523f47e4e9ee6_34_0.png)

Figure 1.3 A simplified representation of RPC.

- OMG's Common Object Request Broker Architecture (CORBA) is a generalization of RPC, which included several improvements on the object and on the primitives of the RPC. This architecture allows developing applications and services that can interoperably communicate with other disparate applications. This architecture is basically developed to bring about a way to implement portability and interoperability of applications across different hardware platforms, OS, and hardware implementations.

- Sun Microsystems's Remote Method Invocation (RMI) is an implementation of RPC. This technology was introduced somewhere near the end of the 1990s. This implementation ensures that the Java applications communicate in an interoperable manner on the distributed architecture, using Java Remote Method Protocol (JRMP).

### 1.1.3.2 Messaging

All the communications that were referred to in the previous section were synchronous communications. Messaging, on the other hand, introduces asynchronous communication in the distributed architecture. Messaging technology introduces message servers, which can deliver to or receive messages from applications. MQSeries from IBM and MSMQ from Microsoft are two examples of the implementation of messaging technologies. Messaging technology is often termed message oriented middleware (MOM). MOM is basically a software implementation that resides on the client side as well as the server side of the client/server or distributed systems. This enables the client/server or distributed systems to communicate using the asynchronous communication, thereby increasing the flexibility of the architecture.

## 1.1.4 Internet and World Wide Web Era

The Defense Research Advanced Projects Agency (DARPA) was previously known as the ARPA or the Advanced Research Projects Agency. In the late 1960s, ARPA initiated the research that led to the development of packet switched networks, called the ARPANET. The ARPANET was a network link established for communication over a network. It was first established between the University of California–Los Angeles and the Stanford Research Institute on October 29, 1969.

By December 1969, initially, this network connected the University of Utah and the University of California–Santa Barbara and soon turned into a much larger network. By 1981, the number of nodes grew to about 213. ARPANET formed the core of network of the networks, what we now call the Internet.

One of the most important contributions to the Internet, as we know it today, was by Tim Berners-Lee, the inventor of the World Wide Web, making the first proposal for it in March 1989. He, with the help of Robert Cailliau, at European Organization for Nuclear Research (CERN), implemented the first successful communication between an HTTP client and a server via the Internet. Tim was also the author of HyperText Markup Language (HTML), which was used as a language for communication over the Internet. HTML provides a means to create structured documents by providing structural semantics for text such as headings, paragraphs, lists, and so on. Even today, HTML is the language of the Web and is the foundation on which all Web pages and Web applications are built.

The Internet Engineering Task Force (IETF) is a large open international community of network designers, operators, vendors, and researchers concerned with the evolution of the Internet architecture and the smooth operation of the Internet. The goal of the IETF is to make the Internet work better by producing high-quality, relevant technical documents that influence the way people design, use, and manage the Internet. To do this, the IETF allows researchers to published their discourses in the form of a Request for Comments (RFC), which is a memorandum published by the IETF describing methods, behaviors, research, or innovations applicable to the working of the Internet and Internet-connected systems. These RFCs are reviewed by the community at large, and some of these RFC proposals are published as Internet standards on the IETF Web site.

The evolution of the Internet and the World Wide Web brought about fundamental changes in the way individuals, educational institutions, governmental departments, the military, and businesses interact. In fact, the Internet has been termed as a revolution more than an evolution, as it has enormously grown owing to the contributions of several organizations, companies, academics, research institutions, and individual professionals all over the world. On the technology front, the Internet uses the TCP/IP as its default protocol. It has introduced the concept of “browser client.” Figure 1.4 shows a typical Web architecture. Note that the Web server forms the front end to the

![](img/4d951c3c967f8c3f7a0523f47e4e9ee6_35_0.png)
