

表 8.3 作为 JSSE 一部分的可用加密算法

| 加密算法 | 加密过程 | 密钥长度（位） |
|---|---|---|
| RSA | 身份验证和密钥交换 | 512 及更大 |
| RC4 | 批量加密 | 128<br>128（40 有效） |
| DES | 批量加密 | 64（56 有效）<br>64（40 有效） |
| Triple DES | 批量加密 | 192（112 有效） |
| AES | 批量加密 | 256<br>128 |
| Diffie-Hellman | 密钥协商 | 1024<br>512 |
| DSA | 身份验证 | 1024 |

## 8.5.2 密码学和 JSSE

如前所述，数据的安全传输还包括在客户端传输前加密数据以及在服务器端解密，反之亦然。因此，JSSE 需要与 Java 安全的其他方面（即 JCA 和 JCE）保持完美同步。表 8.3 说明了 JSSE 的加密功能。

## 8.5.3 JSSE 的核心类和接口

### 8.5.3.1 SocketFactory 和 ServerSocketFactory 类

核心 JSSE 类属于两个包---javax.net 和 javax.net.ssl。两个最重要的类是 SocketFactory 和 ServerSocketFactory 类。javax.net.SocketFactory 类是一个抽象类，用于创建“客户端套接字”。它必须由其他工厂子类化，以创建客户端套接字的特定子类，从而为添加公共套接字级功能提供一般框架。有许多 createSocket() 方法可帮助在客户端系统上创建适当的套接字。javax.net.ServerSocketFactory 类与 SocketFactory 类非常类似；但是，它专门用于创建“服务器套接字”。同样，有许多 createSocket() 方法可帮助在服务器系统上创建适当的套接字。

### 8.5.3.2 SSLSocketFactory 和 SSLServerSocketFactory 类

这些类表示安全套接字工厂。它们是 javax.net.ssl 包的一部分，并有助于创建适当的工厂对象。SSLSocketFactory 类是 javax.net.SocketFactory 的抽象子类，并扩展 java.net.Socket 类。安全套接字工厂封装了在创建时创建和配置安全客户端套接字的详细信息。这包括身份验证密钥、对等证书验证、启用的密码套件等等。同样，javax.net.ssl.SSLSocketFactory 类与 SSLSocketFactory 类类似。该类扩展 javax.net.SocketFactory 类，正如名称所示，该类专门用于创建服务器套接字。

## 8.5.3.3 SSLSocket 和 SSLServerSocket 类

javax.net.ssl.SSLSocket 类是标准 Java java.net.Socket 类的子类。此类的优点在于它支持所有标准套接字方法，并提供特定于安全套接字的其他方法。此类的实例是 SSLSocket。它们封装了其创建所在的 SSLContext。开发人员需要使用适当的 API 来控制套接字实例的安全套接字会话创建。

同样，javax.net.ssl.SSLServerSocket 类与 SSLSocket 类类似，并专门用于创建服务器 SSL 套接字。两个类中都有许多方法有助于在 SSLSocket 和 SSLServerSocket 之间建立 SSL 握手和信息传输。常用方法如下：

- **getEnabledProtocols()/setEnabledProtocols()**—启用协议的获取器和设置器。获取器返回当前由新接受的连接启用的协议名称，而设置器控制哪些特定协议由接受的连接启用。
- **getEnabledCipherSuites()/setEnabledCipherSuites(String[] suites)**—启用密码套件的获取器和设置器。获取器返回当前由新接受的连接启用的密码套件列表，而设置器设置由接受的连接启用的密码套件。
- **getEnableSessionCreation()/setEnableSessionCreation(Boolean flag)**—启用会话创建的获取器和设置器。如果从此服务器套接字创建的套接字可以建立新的 SSL 会话，则获取器返回 true；设置器控制是否可以从此服务器套接字创建的套接字建立新的 SSL 会话。
- **getNeedClientAuth()/setNeedClientAuth(Boolean need)**—客户端授权管理的获取器和设置器。如果新接受的服务器模式 SSLSocket 将需要客户端身份验证，则获取器返回 true；设置器控制接受的服务器模式 SSLSocket 是否最初配置为要求客户端身份验证。
- **getUseClientMode()/setUseClientMode(Boolean model)**—客户端模式管理的获取器和设置器。如果接受的连接将处于 SSL 客户端模式，则获取器返回 true；设置器控制接受的连接是处于（默认）SSL 服务器模式还是 SSL 客户端模式。
- **getWantClientAuth()/setWantClientAuth(Boolean want)**—客户端身份验证的获取器和设置器。如果新接受的服务器模式连接将请求客户端身份验证，则获取器返回 true；设置器控制接受的服务器模式 SSLSocket 是否最初配置为请求客户端身份验证。

以下是特定于 SSLSocket（客户端套接字）的一些方法：

getSSLParameters()/setSSLParameters(SSLParameters params)—管理 SSL 参数的获取器和设置器。获取器检索此 SSLSocket 生效的 SSLParameters，而设置器方法将 SSLParameters 应用于此客户端套接字。

addHandshakeCompletedListener(HandshakeCompletedListener listener) 方法注册一个事件监听器，以接收此连接上 SSL 握手已完成的通知，而 removeHandshakeCompletedListener(HandshakeCompletedListener listener) 方法移除先前注册的握手完成监听器。

## 8.5.3.4 SSLEngine 类

此新抽象中的核心类是 javax.net.ssl.SSLEngine，它是一个非阻塞 I/O SSLEngine。该引擎本质上封装了一个 SSL/TLS 状态机，并纯粹在入站和出站字节缓冲区通道上操作。我们使用图 8.16 中的简单状态图来表示这一点。

- 应用程序在应用程序缓冲区中提供未加密的明文数据，并将其传递给 SSLEngine。
- SSLEngine 处理缓冲区中的数据（或任何握手数据）以生成 SSL/TLS 编码数据，并将其放置在与应用程序关联的网络缓冲区中。
- 应用程序随后适当地将网络缓冲区的内容传输到其对等方。
- 在从其对等方（通过传输）接收 SSL/TLS 编码数据后，应用程序将数据放入网络缓冲区并将其传递给 SSLEngine。

![](img/4d951c3c967f8c3f7a0523f47e4e9ee6_225_0.png)

图 8.16 SSLEngine 类的状态图。

SSLEngine 处理网络缓冲区的内容以生成握手数据或应用程序数据。

要创建 SSLEngine，开发人员需要使用 SSLContext.createSSLEngine() 方法。然后，开发人员必须将引擎配置为客户端或服务器，并配置诸如要使用哪些密码套件以及是否要求客户端身份验证等参数。SSLEngine 有两个方法，wrap() 和 unwrap()，负责生成和消耗网络数据。在初始握手期间，wrap() 和 unwrap() 方法生成和消耗握手数据，应用程序负责传输数据。wrap() 和 unwrap() 序列会重复，直到握手完成。SSLEngine 的每个操作都会生成一个 SSLEngineResult——NEED_UNWRAP、NEED_WRAP 或 FINISHED——SSLEngineResult.HandshakeStatus 字段用于确定下一步需要执行什么操作以推进握手。如果该字段设置为 NEED_UNWRAP，则调用 unwrap() 方法。或者，如果该字段设置为 NEED_WRAP，则调用 wrap() 方法。

## 8.5.4 支持类和接口

SSLContext 是 javax.net.ssl 包中最重要的类之一，也是一个关键类，因为 SSLContext 对象用于创建最重要的对象——SSLSocketFactory、SSLServerSocketFactory 和 SSLEngine。TrustManager 和 TrustManagerFactory 是另外两个支持类/接口。

### 8.5.4.1 SSLContext 类

如前所述，javax.net.ssl.SSLContext 是安全套接字协议实现的引擎类。SSLContext 类的实例充当 SSLSocketFactory 和 SSLEngine 的工厂。此 SSLContext 对象保存在此上下文下创建的所有对象之间共享的所有状态信息。每个 SSLContext 实例通过其 init() 方法进行配置，借助其执行身份验证所需的密钥、证书链和受信任的根 CA 证书。此配置以密钥管理器和信任管理器的形式提供。这些管理器为上下文支持的密码套件的身份验证和密钥协商方面提供支持。目前，仅支持基于 X.509 的管理器。

### 8.5.4.2 TrustManager 接口

要验证安全套接字对等方的远程身份，需要使用一个或多个 TrustManager 初始化 SSLContext 对象。TrustManager 应确定所呈现的身份验证凭据是否可信。如果凭据不可信，连接将被终止。通常，有一个支持基于 X.509 公钥证书（例如 X509TrustManager）的身份验证的单一信任管理器。某些安全套接字实现还可能支持基于其他机制（共享密钥、Kerberos 等）的身份验证。TrustManager 实例可以通过使用 TrustManagerFactory 创建，也可以通过提供此接口的具体实现来创建。

