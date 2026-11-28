
Table 8.3 Encryption Algorithms Available as Part of the JSSE

| Cryptographic Algorithm | Cryptographic Process | Key Lengths (Bits) |
|---|---|---|
| RSA | Authentication and key exchange | 512 and larger |
| RC4 | Bulk encryption | 128<br>128 (40 effective) |
| DES | Bulk encryption | 64 (56 effective)<br>64 (40 effective) |
| Triple DES | Bulk encryption | 192 (112 effective) |
| AES | Bulk encryption | 256<br>128 |
| Diffie-Hellman | Key agreement | 1024<br>512 |
| DSA | Authentication | 1024 |

## 8.5.2 Cryptography and JSSE

As already stated, the secure transport of the data also includes encrypting the data before transfer from the client side and decrypting at the server side and vice versa. JSSE, therefore, needs to be in perfect synchronization with the other aspects of Java security, namely JCA and JCE. Table 8.3 illustrates the cryptographic capabilities of JSSE.

## 8.5.3 Core Classes and Interfaces of JSSE

### 8.5.3.1 SocketFactory and ServerSocketFactory Classes

The core JSSE classes are part of two packages---the javax.net and the javax.net.ssl. The two most important classes are SocketFactory and ServerSocketFactory classes. The javax.net.SocketFactory class is an abstract class and is used to create “client sockets.” It must be subclassed by other factories for creating particular subclasses of client sockets and thus provide a general framework for the addition of public socket-level functionality. There are a number of createSocket() methods that help in creating appropriate sockets on the client system. The javax.net.ServerSocketFactory class is pretty much analogous to the SocketFactory class; however, it is used specifically for creating “server sockets.” Again, there are a number of createSocket() methods that help in creating appropriate sockets on the server system.

### 8.5.3.2 SSLSocketFactory and SSLServerSocketFactory Classes

These classes represent secure socket factories. They are a part of the javax.net.ssl package and help in the creation of an appropriate factory object. The SSLSocketFactory class is an abstract subclass of javax.net.SocketFactory and extends the java.net.Socket class. Secure socket factories encapsulate the details of creating and configuring secure client sockets at the time of their creation. This includes authentication keys, peer certificate validation, enabled cipher suites, and so on. Likewise, the javax.net.ssl.SSLSocketFactory class is analogous to the SSLSocketFactory class. This class extends the javax.net.SocketFactory class, and as the name indicates, this class is used specifically for creating server sockets.

## 8.5.3.3 SSLSocket and SSLServerSocket Classes

The javax.net.ssl.SSLSocket class is a subclass of the standard Java java.net.Socket class. The beauty of this class is that it supports all of the standard socket methods and provides additional methods specific to secure sockets. Instances of this class are the SSLSockets. They encapsulate the SSLContext under which they were created. Developers need to use appropriate APIs to control the creation of secure socket sessions for a socket instance.

Similarly, the javax.net.ssl.SSLServerSocket class is analogous to the SSLSocket class and used specifically for creating server SSL Sockets. There is a number of methods in both the classes that help in establishing SSL handshake and information transportation between SSLSocket and SSLServerSocket. Some of the commonly used methods are the following:

- **getEnabledProtocols()/setEnabledProtocols()**—the getters and setters for enabled protocols. While the getters return the names of the protocols that are currently enabled for use by the newly accepted connections, the setters control which particular protocols are enabled for use by accepted connections.
- **getEnabledCipherSuites()/setEnabledCipherSuites(String[] suites)**—the getters and setters for EnabledCipherSuites. While the getters return the list of cipher suites that are currently enabled for use by newly accepted connections, the setters set the cipher suites enabled for use by accepted connections.
- **getEnableSessionCreation()/setEnableSessionCreation(Boolean flag)**—the getters and setters for EnabledSessionCreation. While the getters return true if new SSL sessions may be established by the sockets that are created from this server socket, the setters control whether new SSL sessions may be established from the sockets that are created from this server socket.
- **getNeedClientAuth()/setNeedClientAuth(Boolean need)**—the getters and setters for managing the client authorization. While the getters return true if client authentication will be required on newly accepted server-mode SSLSockets, the setters control whether accepted server-mode SSLSockets will be initially configured to require client authentication.
- **getUseClientMode()/setUseClientMode(Boolean model)**—the getters and setters for managing the client mode. While the getters return true if accepted connections will be in SSL client mode, the setters control whether accepted connections are in the (default) SSL server mode or the SSL client mode.
- **getWantClientAuth()/setWantClientAuth(Boolean want)**—the getters and setters for client authentication. While the getters return true if client authentication will be requested on newly accepted server-mode connections, the setters control whether accepted server-mode SSLSockets will be initially configured to request client authentication.

Some of those methods that are specific to SSLSocket (client socket) are the following:

getSSLParameters()/setSSLParameters(SSLParameters params)—the getters and setters for managing SSL parameters. While the getters retrieve the SSLParameters in effect for this SSLSocket, the setter method applies SSLParameters to this client socket.

The addHandshakeCompletedListener(HandshakeCompletedListener listener) method registers an event listener to receive notifications that an SSL handshake has completed on this connection, whereas the removeHandshakeCompletedListener(HandshakeCompletedListener listener) method removes a previously registered handshake completion listener.

## 8.5.3.4 The SSLEngine Class

The core class in this new abstraction is javax.net.ssl.SSLEngine, which is a nonblocking I/O SSLEngine. This engine essentially encapsulates an SSL/TLS state machine and purely operates on inbound and outbound byte buffers channels. We use a simple state diagram in Figure 8.16 to represent this.

- The application supplies nonencrypted plaintext data in an application buffer and passes it to the SSLEngine.
- The SSLEngine processes the data from the buffer (or any handshaking data) to produce SSL/TLS encoded data and places it the network buffer associated with the application.
- The application then appropriately transports the contents of the network buffer to its peer.
- Upon receiving SSL/TLS encoded data from its peer (via the transport), the application places the data into a network buffer and passes it to SSLEngine.

![](img/4d951c3c967f8c3f7a0523f47e4e9ee6_225_0.png)

Figure 8.16 State diagram for the SSLEngine class.

The SSLEngine processes the network buffer's contents to produce handshaking data or application data.

To create an SSLEngine, the developer needs to use the SSLContext.createSSLEngine() methods. The developer must then configure the engine as a client or a server and configure the parameters such as which cipher suites to use and whether to require client authentication, and so on. There are two SSLEngine methods, wrap() and unwrap(), that are responsible for generating and consuming network data. During the initial handshaking, the wrap() and unwrap() methods generate and consume handshake data, and the application is responsible for transporting the data. The wrap() and unwrap() sequence is repeated until the handshake is completed. Each operation of the SSLEngine generates a SSLEngineResult—NEED_UNWRAP, NEED_WRAP, or FINISHED—which the SSLEngineResult.HandshakeStatus field is used to determine what operation needs to occur next to move the handshake along. If the field is set to NEED_UNWRAP, the unwrap() method is invoked. Alternatively, if the field is set to NEED_WRAP, the wrap() method is invoked.

## 8.5.4 Support Classes and Interfaces

The SSLContext is one of the most important of the classes in the javax.net.ssl package, and this is a crucial class, as the SSLContext objects are used to create the most important objects—SSLSocketFactory, SSLServerSocketFactory, and SSLEngine. The TrustManager and the TrustManagerFactory are the two other supporting classes/interfaces.

### 8.5.4.1 SSLContext Class

As indicated earlier, the javax.net.ssl.SSLContext is an engine class for an implementation of secure socket protocol. An instance of the SSLContext class acts as a factory for SSLSocketFactories and SSLEngines. This SSLContext object holds all of the state information shared across all objects created under this context. Each SSLContext instance is configured through its init() method with the help of keys, certificate chains, and trusted root CA certificates that it needs to perform authentication. This configuration is provided in the form of key and trust managers. These managers provide support for the authentication and key agreement aspects of the cipher suites supported by the context. Currently, only X.509-based managers are supported.

### 8.5.4.2 TrustManager Interface

To authenticate the remote identity of a secure socket peer, one needs to initialize an SSLContext object with one or more TrustManagers. The TrustManager should determine whether the presented authentication credentials can be trusted. If the credentials cannot be trusted, the connection will be terminated. Typically, there is a single trust manager that supports authentication based on X.509 public key certificates (e.g., X509TrustManager). Some secure socket implementations may also support authentication based on other mechanisms—shared secret keys, Kerberos, and so on. TrustManagers instances are created either by using a TrustManagerFactory or by providing a concrete implementation of this interface.
