

## Section 4

## 数据库编程

Most real-world applications store their data in databases. As a result, this section is devoted to teaching you the essentials of database programming in C#. When you complete the four chapters in this section, you should be able to develop substantial database applications. You should also have a solid foundation for learning other ADO.NET techniques on your own.

大多数现实世界的应用程序将其数据存储在数据库中。因此，本部分致力于教授你在 C# 中进行数据库编程的基础知识。当你完成本部分的四个章节后，你应该能够开发功能丰富的数据库应用程序。你还应该为自行学习其他 ADO.NET 技术打下坚实基础。

To start, chapter 17 introduces you to the concepts and terms you need to know when you develop database applications with ADO.NET. Then, chapters 18 and 19 show you how to use Visual Studio’s data sources feature to develop database applications quickly and easily. Finally, chapter 20 shows you how to write your own ADO.NET code that uses commands to access the underlying database. When you’re done with these chapters, you’ll have the basic skills you need to develop database applications of your own.

首先，第 17 章向你介绍使用 ADO.NET 开发数据库应用程序时需要知道的概念和术语。然后，第 18 章和第 19 章向你展示如何使用 Visual Studio 的数据源功能快速轻松地开发数据库应用程序。最后，第 20 章向你展示如何编写使用命令访问底层数据库的自己的 ADO.NET 代码。当你完成这些章节后，你将具备开发自己的数据库应用程序所需的基本技能。

Remember, though, that you don’t have to read the sections in this book in sequence. So if you prefer, you can skip to section 5 or 6 before returning to this section. If you’re new to programming, that makes sense because database programming is usually the most difficult aspect of application development. Then, when you have more coding experience, you can return to this section and learn the database programming skills that you’re going to need.

不过，请记住，你不必按顺序阅读本书的各个部分。因此，如果你愿意，可以跳到第 5 部分或第 6 部分，然后再回到本部分。如果你是编程新手，这样做是合理的，因为数据库编程通常是应用程序开发中最困难的方面。然后，当你有更多编码经验时，可以回到本部分，学习你将要用到的数据库编程技能。

## An introduction to database programming

## 数据库编程简介

Before you can develop a database application, you need to be familiar with the concepts and terms that apply to database applications. In particular, you need to understand what a relational database is and how you work with it using SQL and ADO.NET. In this chapter, I’ll illustrate these concepts and terms using the Microsoft SQL Server 2014 database server.

在开发数据库应用程序之前，你需要熟悉适用于数据库应用程序的概念和术语。特别是，你需要了解什么是关系数据库，以及如何使用 SQL 和 ADO.NET 来操作它。在本章中，我将使用 Microsoft SQL Server 2014 数据库服务器来说明这些概念和术语。

| 章节 | 页码 |
|------|------|
| **客户端/服务器系统简介** | 528 |
| 客户端/服务器系统的硬件组件 | 528 |
| 客户端/服务器系统的软件组件 | 530 |
| **关系数据库简介** | 532 |
| 表的组织方式 | 532 |
| 数据库中表之间的关联方式 | 534 |
| 表中列的定义方式 | 536 |
| MMABooks 数据库的设计 | 538 |
| **如何使用 SQL 操作关系数据库** | 540 |
| 如何查询单个表 | 540 |
| 如何连接两个或多个表中的数据 | 542 |
| 如何在表中添加、更新和删除数据 | 544 |
| **ADO.NET 简介** | 546 |
| .NET 数据提供程序 | 546 |
| 基本 ADO.NET 组件的工作原理 | 548 |
| 并发与断开连接的数据架构 | 550 |
| 数据集的组织方式 | 552 |
| 如何在不使用数据适配器的情况下处理数据 | 554 |
| 创建 ADO.NET 对象的两种方式 | 556 |
| **透视** | 558 |

### An introduction to client/server systems

### 客户端/服务器系统简介

In case you aren’t familiar with client/server systems, this topic introduces you to their essential hardware and software components. Then, the rest of this chapter presents additional information on these components and on how you can use them in database applications.

如果你不熟悉客户端/服务器系统，本主题将向你介绍其基本的硬件和软件组件。然后，本章的其余部分将介绍这些组件的更多信息，以及如何在数据库应用程序中使用它们。

### The hardware components of a client/server system

### 客户端/服务器系统的硬件组件

Figure 17-1 presents the three hardware components of a client/server system: the clients, the network, and the server. The clients are usually the PCs that are already available on the desktops throughout a company. And the network is made up of the cabling, communication lines, network interface cards, hubs, routers, and other components that connect the clients and the server.

图 17-1 展示了客户端/服务器系统的三个硬件组件：客户端、网络和服务器。客户端通常是公司各办公桌上已有的个人电脑。而网络由连接客户端和服务器的布线、通信线路、网络接口卡、集线器、路由器和其他组件组成。

The server, commonly referred to as a database server, is a computer that has enough processor speed, internal memory (RAM), and disk storage to store the files and databases of the system and provide services to the clients of the system. This computer is usually a high-powered PC, but it can also be a midrange system like an IBM Power System or a Unix system, or even a mainframe system. When a system consists of networks, midrange systems, and mainframe systems, often spread throughout the country or world, it is commonly referred to as an enterprise system.

服务器（通常称为数据库服务器）是一台拥有足够处理器速度、内存（RAM）和磁盘存储空间的计算机，用于存储系统的文件和数据库，并为系统的客户端提供服务。这台计算机通常是高性能个人电脑，但也可以是像 IBM Power System 或 Unix 系统这样的中端系统，甚至是大型机系统。当系统由网络、中端系统和大型机系统组成，并且通常分布在全国或全球各地时，它通常被称为企业系统。

To back up the files of a client/server system, a server usually has a tape drive or some other form of offline storage. It often has one or more printers or specialized devices that can be shared by the users of the system. And it can provide programs or services like email that can be accessed by all the users of the system. In larger networks, however, features such as backup, printing, and email are provided by separate servers. That way, the database server can be dedicated to the task of handling database requests.

为了备份客户端/服务器系统的文件，服务器通常配备磁带驱动器或其他形式的脱机存储。它通常配备一台或多台打印机或系统用户可共享的专用设备。并且它可以提供所有系统用户都可以访问的程序或服务，例如电子邮件。然而，在较大的网络中，备份、打印和电子邮件等功能由独立的服务器提供。这样，数据库服务器就可以专门用于处理数据库请求。

In a simple client/server system, the clients and the server are part of a local area network (LAN). However, two or more LANs that reside at separate geographical locations can be connected as part of a larger network such as a wide area network (WAN). In addition, individual systems or networks can be connected over the Internet.

在简单的客户端/服务器系统中，客户端和服务器是局域网（LAN）的一部分。然而，位于不同地理位置的两个或多个局域网可以连接为更大网络（如广域网 WAN）的一部分。此外，单个系统或网络可以通过 Internet 相互连接。

### A simple client/server system

### 简单的客户端/服务器系统

![](img/71238040e6ebdb807ff663de9d2d2b61_554_0.png)

### The three hardware components of a client/server system

### 客户端/服务器系统的三个硬件组件

- The clients are the PCs, Macintoshs, or workstations of the system.
- The server is a computer that stores the files and databases of the system and provides services to the clients. When it stores databases, it's often referred to as a database server.
- The network consists of the cabling, communication lines, and other components that connect the clients and the servers of the system.

- 客户端是系统的个人电脑、Macintosh 或工作站。
- 服务器是一台存储系统文件和数据库并为客户端提供服务的计算机。当它存储数据库时，通常被称为数据库服务器。
- 网络由连接系统中客户端和服务器的布线、通信线路和其他组件组成。

### Client/server system implementations

### 客户端/服务器系统实现

- In a simple client/server system like the one shown above, the server is typically a high-powered PC that communicates with the clients over a local area network (LAN).
- The server can also be a midrange system, like an IBM Power System or a Unix system, or it can be a mainframe system. Then, special hardware and software components are required to make it possible for the clients to communicate with the midrange and mainframe systems.
- A client/server system can also consist of one or more PC-based systems, one or more midrange systems, and a mainframe system in dispersed geographical locations. This type of system is commonly referred to as an enterprise system.
- Individual systems and LANs can be connected and share data over larger private networks, such as a wide area network (WAN) or a public network like the Internet.

- 在像上面所示的简单客户端/服务器系统中，服务器通常是一台通过局域网（LAN）与客户端通信的高性能个人电脑。
- 服务器也可以是中端系统，例如 IBM Power System 或 Unix 系统，也可以是大型机系统。此时，需要特殊的硬件和软件组件，才能使客户端能够与中端系统和大型机系统通信。
- 客户端/服务器系统也可以由一个或多个基于个人电脑的系统、一个或多个中端系统以及分散在地理位置上的大型机系统组成。这种类型的系统通常被称为企业系统。
- 单个系统和局域网可以通过更大的专用网络（如广域网 WAN 或像 Internet 这样的公共网络）相互连接并共享数据。

### The software components of a client/server system

### 客户端/服务器系统的软件组件

Figure 17-2 presents the software components of a typical client/server system. In addition to a *network operating system* that manages the functions of the network, the server requires a *database management system (DBMS)* like Microsoft SQL Server, Oracle, or MySQL. This DBMS manages the databases that are stored on the server.

图 17-2 展示了典型客户端/服务器系统的软件组件。除了管理网络功能的*网络操作系统*之外，服务器还需要像 Microsoft SQL Server、Oracle 或 MySQL 这样的*数据库管理系统 (DBMS)*。这个 DBMS 管理存储在服务器上的数据库。

In contrast to a server, each client requires *application software* to perform useful work. This can be a purchased software package like a financial accounting package, or it can be custom software that’s developed for a specific application. This book, of course, shows you how to use C# for developing custom software for database applications.

与服务器不同，每个客户端都需要*应用程序软件*来执行有用的工作。这可以是像财务会计软件包这样的购买软件包，也可以是为特定应用程序开发的定制软件。当然，本书将向你展示如何使用 C# 为数据库应用程序开发定制软件。

Although the application software is run on the client, it uses data that’s stored on the server. To make this communication between the client and the data source possible for a C# application, the client accesses the database via a *data access API* such as ADO.NET 4.5.

尽管应用程序软件在客户端上运行，但它使用的是存储在服务器上的数据。为了使 C# 应用程序能够在客户端和数据源之间进行这种通信，客户端通过像 ADO.NET 4.5 这样的*数据访问 API* 来访问数据库。

Once the software for both client and server is installed, the client communicates with the server by passing *SQL queries* (or just *queries*) to the DBMS through the data access API. These queries are written in a standard language called *Structured Query Language (SQL)*. SQL lets any application communicate with any DBMS. After the client sends a query to the DBMS, the DBMS interprets the query and sends the results back to the client. (In conversation, SQL is pronounced as either S-Q-L or *sequel*.)

一旦客户端和服务器的软件都已安装，客户端就会通过数据访问 API 将 *SQL 查询*（或简称 *查询*）传递给 DBMS 来与服务器通信。这些查询是用一种称为 *结构化查询语言 (SQL)* 的标准语言编写的。SQL 允许任何应用程序与任何 DBMS 通信。客户端向 DBMS 发送查询后，DBMS 会解释查询并将结果发回给客户端。（在会话中，SQL 的发音可以是 S-Q-L 或 *sequel*。）

As you can see in this figure, the processing done by a client/server system is divided between the clients and the server. In this case, the DBMS on the server is processing requests made by the application running on the client. Theoretically, at least, this balances the workload between the clients and the server so the system works more efficiently. In contrast, in a file-handling system, the clients do all of the work because the server is used only to store the files that are used by the clients.

如你在本图中所见，客户端/服务器系统的处理工作在客户端和服务器之间分配。在此示例中，服务器上的 DBMS 正在处理客户端上运行的应用程序发出的请求。至少在理论上，这在客户端和服务器之间平衡了工作负载，使系统运行更高效。相比之下，在文件处理系统中，客户端完成所有工作，因为服务器仅用于存储客户端使用的文件。

