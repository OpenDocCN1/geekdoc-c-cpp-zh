more readable.

The KDC runs on a domain controller (DC) as a privileged process. Every DC replica will have access to its own KDC to reduce the time required for user authentication. The actual user identification information is contained within the Active Directory, which also runs on the DC as a privileged process. It takes the combination of these two processes to perform user authentication.

Active Directory also performs other Kerberos-related tasks. For example, it performs multiple master update and replication so it can add new users at any DC. This same feature allows the administrator to make changes to the user's group membership or change the user's password.

# Public Key Infrastructure (PKI)

We'll discuss three PKI components. The first is SSL. SSL relies on encryption and digital certificates to do its work. If you're paranoid about security, you can even combine these two security methods—they're not mutually exclusive.

The second component is Private Communication Technology (PCT). Microsoft and the IETF have worked together to create this low-level protocol. Like SSL, PCT prevents crackers from eavesdropping on communications between a client and server using encryption, authentication, and digital signatures. As with SSL, client authentication is optional.

The third component is Transport Layer Security (TLS). This is yet another technology based on SSL that's supposed to cure the woes of data communication on the Internet. The main benefit of TLS is privacy. It provides the means to detect message tampering, interception, and forgery.

# Working with SSL

SSL is an easy protocol to understand. Windows 2000 requests a digital certificate from the client machine. The client can likewise request a digital certificate from Windows 2000. A third-party vendor, such as VeriSign, that can vouch for the identity of both parties issues the digital certificate. However, the certificate exchange procedure is more complex than sending a digital certificate from one machine to another. Here's the six-step SSL authentication process.

+   1. The client sends Windows 2000 an unencrypted random message along with its VeriSign-signed certificate (which contains the client's public key). VeriSign encrypted the certificate using its private key. Since everyone has VeriSign's public key, Windows 2000 can decrypt the certificate and check it for accuracy.
+   2. Once Windows 2000 confirms that it's received a valid certificate and public key from the client, it tells the client to send an encrypted version of its original message.
+   3. The client computes a digest of its original random message and then encrypts it using its private key.
+   4. Windows 2000 uses the client's public key to decrypt the digest.
+   5. Windows 2000 compares the decrypted digest to a digest it generates from the random message originally sent in unencrypted form by the client.
+   6. If the two digests match, Windows 2000 authenticates the client.

# Working with PCT

PCT assumes that you have a reliable transport protocol in place such as TCP. Some people look at TCP/IP as a single protocol, but it isn't. TCP is the transport part of the