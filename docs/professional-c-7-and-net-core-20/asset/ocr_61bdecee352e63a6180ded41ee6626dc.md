# SUMMARY

This chapter described the .NET classes available in the System.Net namespace for communication across networks. You have seen some of the .NET base classes that deal with opening client connections on the network and Internet, and how to send requests to and receive responses from servers.

As a rule of thumb, when programming with classes in the System.Net namespace, you should always try to use the most generic class possible. For instance, using the TcpClient class instead of the Socket class isolates your code from many of the lower-level socket details. Moving one step higher, the HttpClient class is an easy way to make use of the HTTP protocol.

This book covers much more networking than the core networking features you’ve seen in this chapter. Chapter 32 covers ASP.NET Web API to offer services using the HTTP protocol. In Bonus Chapter 3, which you can find online, you read about WebHooks and SignalR—two technologies that offers event-driven communication.

In the next chapter, you read about security. You can see the CryptoStream in action for encrypting streams, no matter whether they are used with files or networking.