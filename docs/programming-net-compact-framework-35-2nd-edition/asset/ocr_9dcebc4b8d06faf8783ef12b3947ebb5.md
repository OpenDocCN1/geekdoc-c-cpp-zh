And finally, fault contracts are not supported in the .NET Compact Framework. Fault contracts enable exception handling to pass over the WCF wire from service to client. This means that WCF services that may have Windows Mobile clients cannot allow unhandled exceptions.

This concludes this brief introduction to the basic concepts of WCF. With these concepts in mind, we now turn our attention to adding WCF support to Windows Mobile applications. In the sections that follow, we show the steps to implementing a WCF service and the steps for accessing such a service from a .NET Compact Framework program running on a Windows Mobile device.

# 10.2 Creating a WCF Service

Most WCF code will probably be deployed in a client/server topology, although there is nothing about WCF itself to prevent other topologies including token-passing ring, peer-to-peer, or N-tier. The server side of the equation is referred to as a WCF service. As is common with server-side software, the startup of a server component must occur chronologically before the startup of a client; once started, the server sits and waits for client connections.

The .NET Compact Framework does not support the creation of WCF services. Among other missing elements is the ServiceHost class, which enables a process to host a WCF service. For this reason, we build our WCF service using the .NET Framework 3.5. Once built, our WCF service can run on a desktop (or server) version of Microsoft Windows. Any computer suitable for hosting a Windows Mobile development system is also suitable for hosting a WCF service.

# 10.2.1 Generating the Code

In Visual Studio 2008 you can create a WCF service with a few mouse clicks. The service has both a service contract and a data contract. The resulting code provides a straightforward example to help you learn to define your own WCF contracts. To create a WCF service, follow these steps in Visual Studio 2008.

+   1. Summon the New Project Wizard (File | New | Project).
+   2. In the “Project type” window, expand your favorite language (e.g., C#) and click WCF.
+   3. In the “Installed templates” window, select WCF Service Library.
+   4. Provide a name for the library and click OK.