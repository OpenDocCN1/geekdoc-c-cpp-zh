# Ports: They're Not Just for Ships

As described earlier, each computer or host on a network is uniquely identified by an address. How does your computer realize which of possibly many applications running are meant to receive a given message arriving on the network? This is determined by the port at which the message is targeted. The port is another number, in this case an integer value from 1 to 32,767. The unique combination of address and port identifies the target application.

For example, assume you currently have a Web server (IIS) running, as well as an SMTP server, and a few browser windows open. When a network message comes in, how does the operating system “know” which of these applications should receive the packet? Each of the applications (either client or server) that may receive a message is assigned a unique port number. In the case of servers, this is typically a fixed number, whereas client applications, such as your Web browser, are assigned a random available port.

To make communication with servers easier, they typically use a well-known assigned port. In the case of Web servers, this is port 80, while SMTP servers use port 25. You can see a list of common servers and their ports in the file \windir\system32\drivers\etc\services.

A small segment of this file appears as below:

| smtp | 25/tcp | mail | #Simple Mail Transfer Protocol |
| time | 37/tcp | timeserver | |
| time | 37/udp | timeserver | |
| rlp | 39/udp | resource | #Resource Location Protocol |
| nameserver | 42/tcp | name | #Host Name Server |
| nameserver | 42/udp | name | #Host Name Server |
| nicname | 43/tcp | whois | |
| domain | 53/tcp | | #Domain Name Server |
| domain | 53/udp | | #Domain Name Server |
| bootps | 67/udp | dhcps | #Bootstrap Protocol Server |
| bootpc | 68/udp | dhcpc | #Bootstrap Protocol Client |
| tftp | 69/udp | | #Trivial File Transfer |
| gopher | 70/tcp | | |
| finger | 79/tcp | | |
| http | 80/tcp | www-http | #World Wide Web |

If you're writing a server application, then you can either use these common port numbers (and you should if you're attempting to write a common type of server) or choose your own. If you're writing a new type of server, then you should choose a port that has not been assigned to another server; choosing a port higher than 1024 should prevent any conflicts, as these are not assigned. When writing a client application, there is typically no need to assign a port, as a dynamic port is assigned to the client for communication with a server.

> Ports below 1024 should be considered secure ports, and applications that use them should have administrative access.

# Firewalls: Can't Live with Them, Can't Live without Them

Many people have a love-hate relationship with firewalls. While they are invaluable in today's network, sometimes it would be nice if they got out of the way. A firewall is a piece of hardware or software that monitors network traffic, either incoming, outgoing, or both. It can be configured to allow only particular ports or applications to transmit information beyond it. Firewalls protect against hackers or viruses that may attempt to connect to open ports, leveraging them to their own ends. They protect against spyware applications that may attempt to communicate out from your machine. As a means of protecting the network, your computer(s) and your data, they are invaluable. However, they also “protect” against any network programming you may attempt to do. You must invariably cooperate with your network