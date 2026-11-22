# # Challenge 1: Service Access and Configuration

Components in a stand-alone application can collaborate within a single address space by passing parameters via function calls and by accessing global variables. In contrast, components in networked applications can collaborate using:

+   - Interprocess communication (IPC) mechanisms, for example shared memory, pipes, and Sockets [Ste98], which are based on network protocols like TCP, UDP and IP [Ste93], or ATM [CFFT97].

+   - Communication protocols [Ste93], such as TELNET, FTP, SMTP, HTTP, and LDAP, which are used by many types of services, for example remote log-in, file transfer, email, Web content delivery, and distributed directories, to export cohesive software components and functionality to applications.

+   - Remote operations on application-level service components using high-level communication middleware, such as COM+ [Box97] and CORBA [OMG98c].

Applications and software components can access these communication mechanisms via programming APIs defined at all levels of abstraction in a networked system:

![](bbox=[0.15, 0.55, 0.85, 0.85])