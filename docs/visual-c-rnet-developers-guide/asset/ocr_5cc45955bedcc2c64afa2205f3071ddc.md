preliminary, so the material in this section will likely change. However, as previously mentioned. TLS cures some of the privacy woes of current Internet communication by detecting certain types of message tampering.

As with every other protocol on the market, TLS relies on careful handshaking to connect the client and server. TLS uses a four-step connection process, as outlined here:

+   1. Create a connection between client and server to negotiate a cipher suite.
+   2. Authenticate the client and server so that both parties can identify each other. The cipher suite determines the method and form of negotiation. However, the client and server will normally exchange digital certificates as part of the authentication process.
+   3. Exchange a key used to encrypt data. The client and server independently create random numbers. They exchange these numbers, perform some manipulation with them, and create a Master Secret key. This key allows secure data encryption, since it doesn't rely on the client or server alone.
+   4. Begin exchanging data between the client and server. The data exchange relies on a record format similar to PCT. The client or server encrypts each record individually.

# Distributed Password Authentication (DPA)

DPA is a challenge/response password-based security methodology that relies on a trusted third party authentication server. It's part of the Microsoft Commercial Internet System (MCIS). MCIS is used as a back-end Internet service that multiple sites can link to, allowing a user to move from one membership site to another without reentering any authentication information (unless required for higher level access).

When using this protocol, the user provides a username, which isn't necessarily unique to that user, along with a valid password when requested to do so by a server. The server then requests validation from the authentication server before granting access to the user.

There are actually three different levels of username supported by DPA: single user, group name, and generic name. The generic name option is the most interesting, since it allows the server to access usernames like WORD_USERS, in place of a specific username like Tom. In addition, generic names don't have to appear on the server as a specific group as Administrators would.