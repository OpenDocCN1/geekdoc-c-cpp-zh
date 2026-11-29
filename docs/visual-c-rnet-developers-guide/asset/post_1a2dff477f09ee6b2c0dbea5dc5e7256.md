
must also supply a domain name since the client must be part of the server's domain or exist in one of the trusted domains that the server recognizes. Since Windows 2000 Challenge/Response automatically uses encryption to pass information between the client and server, it's more secure than the basic authentication provided by the server.

How does the client know to send the username and password to the server? The server requests the information as part of a header. The server sends an error message (401 Access Denied) that tells the client to request secure access. It's important to realize that what you see in the browser doesn't include everything that the browser actually receives from the server. What you see in the browser is the information that the server wants you to see after the browser strips off any header information. For example, the server tells the browser what type of information it's receiving so that the browser can activate a helper application if necessary.

The second method relies on a digital signature technology known as SSL (Secure Sockets Layer). Windows 2000 requests a digital certificate from the client machine. The client can likewise request a digital certificate from Windows 2000. The client and server obtain these digital certificates from a third-party vendor such as VeriSign. (See the “Working with SSL” section later in this chapter for details on how SSL works.)

**Caution** If you choose to implement basic security on your Internet site, you must use Secure Sockets Layer (SSL) to ensure secure transmission of username and password information. Using basic security without SSL transmits the username and password in plain text, making it very easy for someone to intercept the username and password and use them to gain access to your secured Internet site.

## Using Digital Signatures

Many developers refer to digital signatures as certificates. Whichever term you use, think of digital signatures as you would a driver's license, since it has the same function. A digital signature identifies some Internet object—who created it and when—and could potentially provide other information. If the object is a client or server, a digital signature shows the current owner of that object. The digital signature, like a driver's license, also expires— forcing vendors to keep proving their identity. The expiration date also gives crackers a lot less time to figure out how to steal the certificate. (Since each certificate is a separate item, learning to steal one won't necessarily buy the cracker anything.) Using a digital signature helps to keep everyone honest, because it forces everyone to go through a central verification point. A digital signature avoids the one big problem with the honor system used by the Internet to date: it doesn't rely on one person to maintain the security of your machine.

Of course, digital certificates aren't perfect. The VeriSign debacle (see the InfoWorld article at http://www.infoworld.com/articles/hn/xml/01/03/22/010322hnmicromiversign.xml for details) leaves the integrity of digital certificates in doubt. Fortunately, the release of a false digital certificate is still extremely unlikely. You can trust the integrity of the digital certificate in most cases. Still, it pays to provide additional security in an application that forces the user to acknowledge trust in the vendor's certificate.

Implementing a digital signature—especially from the client end—is straightforward. In most cases, you'll find that vendors provide a standard certificate recognized by any browser or server with that capability, but there are some differences in the way the certificates actually accomplish the task. VeriSign offers several levels of digital certificate. Make sure you get the right level for the job at hand. Unfortunately, this information changes from time-to-time, so you'll want to visit the VeriSign site at http://www.verisign.com for details. See the "Internet Component Download Mechanics" section of this chapter for information on using digital certificates to sign your controls.

## Kerberos

Kerberos is a private key protocol. This means Kerberos is limited to use between sites that know each other, since the sites have to agree on keys in advance. In other words, you'll normally restrict your use of Kerberos to the local network, a virtual private network (VPN), or intranet communications.

> **Note**
> 
> Microsoft is always looking for ways to enhance the security that Windows provides. One of the new features for Windows 2000 is an authentication requirement. Windows must authenticate users before they gain access to an NTFS partition. In addition, NTFS uses the Kerberos 5 Protocol to secure data on the drive. These protection upgrades reduce the probability that someone will steal data from your drive. It's always important to combine security monitoring with new security features.

The concept behind Kerberos operation is simple. Kerberos uses tickets to enforce security. The user must have a ticket for each service that he or she wants to access. The following sequence of events occurs every time a user requires access to the local server using Kerberos.

- 1. The user requests access to a server or other resource.
- 2. The server, in turn, asks for the user's identification.
- 3. Once the server has gotten the user's identification, it sends the information to the Key Distribution Center (KDC).
- 4. The KDC checks the user's identity.
- 5. If the user has the required permissions, the KDC provides tickets for each of the required services or resources.
- 6. The user provides a ticket for each service or resource needed. This ticket identifies the user and optionally carries the user's access level information so that the service or resource doesn't provide too much access.

Kerberos represents the primary authentication method for Windows 2000, which is a departure from the NTLM authentication used in the past. The version of Kerberos used in Windows 2000 is mostly compatible with the Version 5 Kerberos used for authentication on other platforms. Windows 2000 does use nonstandard Kerberos extensions (you can read about problems they cause at http://www.cnn.com/2000/TECH/computing/05/10/w2k.brew.idg/). The security community is more than a little upset about the extensions to an approved standard, and you'll find that they do cause platform compatibility issues. These nonstandard extensions also make it possible to expand Kerberos to allow for nonstandard methods of user identification. For example, you can use smart cards in place of a username and password for identification purposes. As a developer, you'll need to make a choice about Windows 2000 Kerberos support. If you're running an all-Windows shop, the decision should be painless.

> **Caution**
> 
> Browser Alert
> 
> Kerberos is an internationally approved authentication standard from the Internet Engineering Task Force (IETF). You can find out more about Kerberos at: http://www.ietf.org/rfc/rfc1510.txt. Another good place to look for non-Microsoft Kerberos information is the MIT site at: http://web.mit.edu/kerberos/www/. The information on this second Web site isn't as technically intense as the IETF information, but it is a lot more readable.

The KDC runs on a domain controller (DC) as a privileged process. Every DC replica will have access to its own KDC to reduce the time required for user authentication. The actual user identification information is contained within the Active Directory, which also runs on the DC as a privileged process. It takes the combination of these two processes to perform user authentication.

Active Directory also performs other Kerberos-related tasks. For example, it performs multiple master update and replication so it can add new users at any DC. This same feature allows the administrator to make changes to the user's group membership or change the user's password.

## Public Key Infrastructure (PKI)

We'll discuss three PKI components. The first is SSL. SSL relies on encryption and digital certificates to do its work. If you're paranoid about security, you can even combine these two security methods—they're not mutually exclusive.

The second component is Private Communication Technology (PCT). Microsoft and the IETF have worked together to create this low-level protocol. Like SSL, PCT prevents crackers from eavesdropping on communications between a client and server using encryption, authentication, and digital signatures. As with SSL, client authentication is optional.

The third component is Transport Layer Security (TLS). This is yet another technology based on SSL that's supposed to cure the woes of data communication on the Internet. The main benefit of TLS is privacy. It provides the means to detect message tampering, interception, and forgery.

## Working with SSL

SSL is an easy protocol to understand. Windows 2000 requests a digital certificate from the client machine. The client can likewise request a digital certificate from Windows 2000. A third-party vendor, such as VeriSign, that can vouch for the identity of both parties issues the digital certificate. However, the certificate exchange procedure is more complex than sending a digital certificate from one machine to another. Here's the six-step SSL authentication process.

- 1. The client sends Windows 2000 an unencrypted random message along with its VeriSign-signed certificate (which contains the client's public key). VeriSign encrypted the certificate using its private key. Since everyone has VeriSign's public key, Windows 2000 can decrypt the certificate and check it for accuracy.
- 2. Once Windows 2000 confirms that it's received a valid certificate and public key from the client, it tells the client to send an encrypted version of its original message.
- 3. The client computes a digest of its original random message and then encrypts it using its private key.
- 4. Windows 2000 uses the client's public key to decrypt the digest.
- 5. Windows 2000 compares the decrypted digest to a digest it generates from the random message originally sent in unencrypted form by the client.
- 6. If the two digests match, Windows 2000 authenticates the client.

## Working with PCT

PCT assumes that you have a reliable transport protocol in place such as TCP. Some people look at TCP/IP as a single protocol, but it isn't. TCP is the transport part of the
