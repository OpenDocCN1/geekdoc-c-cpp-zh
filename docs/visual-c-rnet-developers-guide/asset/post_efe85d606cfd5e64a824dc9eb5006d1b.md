
protocol, while IP is the data transfer portion of the protocol. IP doesn't provide any form of data encryption. When you use TCP/IP, your data is open to anyone who wants to see it. Using a protocol such as TCP/PCT or TCP/SSL makes your communications secure. PCT corrects several problems with SSL, as described in the following list.

- **Simplified message and record structures** Reconnected sessions require a single message in each direction if you don't enable client authentication. Even with client authentication, a reconnection requires only two messages in each direction.

- **Extended cryptographic negotiation** PCT supports more algorithms than SSL. This means that it can support a broader range of protocol characteristics and that it negotiates those characteristics individually. For example, the common characteristics include cipher type, server certificate type, a hash function type, and a key exchange type.

- **Improved message authentication keys** The message authentication keys are separate from the encryption keys under PCT. This means messages can use a long key, ensuring secure transmission even if the encryption key is short or nonexistent.

- **Patched security hole** PCT uses a client authentication based on the cipher negotiated during a session. This prevents someone from capturing the client authentication key, disconnecting the original client, and then reconnecting to the server using the stolen key. The client must know both the cipher and the key to gain access to the server.

- **Addition of Verify Prelude field** During the initial handshaking process, communication between the client and server occurs in the clear. This field makes it possible for the client and server to detect any tampering with these "in the clear" communications.

> **Note** Even though SSL version 3 also provides a Verify Prelude field type capability, a cracker can get around it by changing the protocol version number to 2, which didn't include this feature. Since SSL version 3 is fully version 2 compliant, neither client or server will notice the change.

Now that we have a few of the basics down, let's look at how PCT works. PCT uses variable-length records as a means of communication. Every record contains a header that defines the kind of message it contains. There are two kinds of messages: application and protocol messages. Application messages always contain data and can use the standard PCT or datagram formats. A protocol message contains key management, error, or handshake information.

**Browser Alert** If you want to find out about the status of PCT, check the W3C Web site at: http://www.w3.org/Security/. This site has details on current Internet security technologies, including TLS, PCT, and SSL. You can find Microsoft information on the subject at http://msdn.microsoft.com/library/psdk/secpack/channel_6x4c.htm.

A PCT protocol connection begins with a handshake phase. This is where the handshake management message type comes into play. The client and server exchange several pieces of information, beginning with the negotiation of a session key for the connection. In other words, the client and server decide on a secret password to use for talking to each other. The client and server authenticate each other during this time as well. Once the client and server determine that they can trust each other, they decide on the master key used for encrypting all other messages.

### Working with TLS

The details of TLS are sketchy as of this writing. The Microsoft documentation at http://msdn.microsoft.com/library/psdk/secpack/channel_4s4.htm is marked as preliminary, so the material in this section will likely change. However, as previously mentioned, TLS cures some of the privacy woes of current Internet communication by detecting certain types of message tampering.

As with every other protocol on the market, TLS relies on careful handshaking to connect the client and server. TLS uses a four-step connection process, as outlined here:

- 1. Create a connection between client and server to negotiate a cipher suite.
- 2. Authenticate the client and server so that both parties can identify each other. The cipher suite determines the method and form of negotiation. However, the client and server will normally exchange digital certificates as part of the authentication process.
- 3. Exchange a key used to encrypt data. The client and server independently create random numbers. They exchange these numbers, perform some manipulation with them, and create a Master Secret key. This key allows secure data encryption, since it doesn't rely on the client or server alone.
- 4. Begin exchanging data between the client and server. The data exchange relies on a record format similar to PCT. The client or server encrypts each record individually.

### Distributed Password Authentication (DPA)

DPA is a challenge/response password-based security methodology that relies on a trusted third party authentication server. It's part of the Microsoft Commercial Internet System (MCIS). MCIS is used as a back-end Internet service that multiple sites can link to, allowing a user to move from one membership site to another without reentering any authentication information (unless required for higher level access).

When using this protocol, the user provides a username, which isn't necessarily unique to that user, along with a valid password when requested to do so by a server. The server then requests validation from the authentication server before granting access to the user.

There are actually three different levels of username supported by DPA: single user, group name, and generic name. The generic name option is the most interesting, since it allows the server to access usernames like WORD_USERS, in place of a specific username like Tom. In addition, generic names don't have to appear on the server as a specific group as Administrators would.

## Chapter 16: Creating Administrative Tools

### Overview

Look through any trade press or browse any technical magazine and you're likely to find more than a few vendors hawking administration tools of various types. Network administrators, developers, management, and anyone else who works on large computer networks need tools to get anything done. Unfortunately, no matter how well a third party vendor designs a tool, it's still a generic tool made for a target audience. Vendors don't make money by customizing tools for an individual company's needs (unless that's their main business and they get well paid for the effort).

Windows 2000/XP ships with a generic tool that you can easily customize called Microsoft Management Console (MMC). This tool is actually nothing more than a framework with a well-documented interface. The method someone uses to interact with the framework is up to them. Of course, that level of flexibility opens new doors for the developer who wants to create custom tools that really do what a company needs them to do.

This chapter is going to look at creating administrative tools. The first three sections will discuss three issues that I consider important when building a tool. First, we'll talk about the kinds of tools that you can create. MMC is extremely flexible, but even it can't support every potential tool type on the market. Second, we'll talk about how you can determine the right tool for the job. In other words, we'll talk about how you can design an MMC snap-in with a particular use in mind. Third, we'll talk about Internet access. The world of network administrators is no longer tied to LANs or WANs. Developers need to plan for network administrators who could potentially require access to computers anywhere in the world.

The fourth section of the chapter will show you how to create an MMC snap-in. This snap-in is a server information display. You'll find that getting information is one of the reasons to design a new administrator tool. Network administrators need displays that tell them what they need to know quickly. Many MMC snap-ins aren't organized very well. The network administrator suffers from information overload from displays that contain a lot of information that _someone_ might need, just not that administrator. Creating a useful informational MMC snap-in is a good place to start because you don't need to worry much about user interaction requirements.

The **final section** of the chapter will talk about HTML-based tools. Not only do developers need to consider the Internet, they need to think about the size of some of the tools that network administrators will use in the future as well. Some tools will have to work on PDAs or perhaps even a telephone in the future. Using HTML-based tools provides one way to scale a tool up or down to meet the need of the moment.

### An Overview of Tool Types

You can classify the tools that administrators commonly use on a network in many different ways. The job that the tool is required to perform will affect its appearance—what capabilities the tool possesses. The following sections will help you understand the various tool types. These sections will provide you with some basic ideas for building your own tools. Knowing what kind of tool you want to build is the first step to creating it.

### Categorizing by Usage
