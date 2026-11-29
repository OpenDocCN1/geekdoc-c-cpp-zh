
The technology for computer time-sharing required a controller that would slice up the tasks received from various sources, reassemble and execute each, so the results would then be re-sliced to be sent back. Something similar would be required for secure communication across multiple computers. The communications lines themselves would have to be “time-shared” with a similar “slicing” behavior as well.

In 1961, a graduate student at MIT, Len Kleinrock, “was made aware of a problem that the military was having in what we now call data network-sending messages around in a reliable way, in a hostile environment, efficiently. So [he] started doing some research in data networks [and he] uncovered the underlying principles of packet switching, of message switching, of burst communications, of data networking.”115

Packet switching “entails packaging data in specially formatted units (called packets) that are typically routed from source to destination using network switches and routers. Each packet contains address information that identifies the sending computer and intended recipient. Using these addresses, network switches and routers determine how best to transfer the packet between hops on the path to its destination.”116

The point is that there is no single route that is pre-defined from beginning to end. Each packet goes to a node, and is then passed along to what seems the most reasonable next node to get it where it is going. It is not necessarily even the shortest route. Each node independently decides the next node, according to the rules defined in a protocol. A protocol is “the rules for exchanging those messages in or between computing systems and in telecommunications... the rules for exchanging those messages in or between computing systems and in telecommunications.”117 (More about protocols, below.)

115 Stephen Segaller. Nerds 2.0.1: A Brief History of the Internet. (New York: TV Books). 33.

116 Bradley Mitchell. 2011. “What Is Packet Switching on Computer Networks?” About.com Wireless/Networking. Retrieved 7/27/2011 from http://compnetworking.about.com/od/networkprotocols/f/packet-switch.htm.

117 Wikipedia. 2011. “Communications Protocol”. Retrieved 8/4/2011 from http://en.wikipedia.org/wiki/Communications_protocol.

Thus, each packet finds its own way to its destination and is reunited with its followers only when all the packets that constitute a message get there.

Recognizing “the theoretical feasibility of communications using packets rather than circuits, was a major step along the path towards computer networking...In late 1966 Lawrence G. Roberts went to DARPA to develop the computer network concept and quickly put together his plan for the ARPANET, publishing it in 1967.”118

One other problem that had to be dealt with was the fact that the computers involved in all of this communication were made by different manufacturers and had different languages for communicating with the outside world.

An Interface Message Processor (IMP) is a small computer that translates from the communication language to that required for communication with one local machine.

In September 1969, the company, Bolt Beranek and Newman (BBN), installed the first IMP at UCLA and the first host computer was connected to a network. Stanford Research Institute (SRI) provided a second node. By the end of 1969, four computers were attached. They had a network.

Elaborating on the definition above, a protocol (or, more formally, a communications protocol) is “a formal description of digital message formats and the rules for exchanging those messages in or between computing systems and in telecommunications.

“Protocols may include signaling, authentication and error detection and correction capabilities.

“The specified behavior is typically independent of how it is to be implemented. A protocol can therefore be implemented as hardware or software or both.”119

“In December 1970 the Network Working Group (NWG) working under S. Crocker finished the initial ARPANET Host-to-Host protocol, called the Network Control Protocol (NCP). As the ARPANET sites completed implementing NCP during the period 1971-1972, the network users finally could begin to develop applications

**NLS**, or the 'oN-Line System', was a revolutionary computer collaboration system designed by Douglas Engelbart and implemented by researchers at the Augmentation Research Center (ARC) at the Stanford Research Institute (SRI) during the 1960s. The NLS system[sic] was the first to employ the practical use of hypertext links, the mouse (co-invented by Engelbart and colleague Bill English), raster-scan video monitors, information organized by relevance, screen windowing, presentation programs, and other modern computing concepts. It was funded by the Defense Advanced Research Projects Agency, NASA, and the U.S. Air Force. In December of 1968, Engelbart demonstrated a hypertext interface to the public for the first time".

While tinkerers had invented e-mail-like features as far back as the 1960s, “Ray Tomlinson is credited with inventing email in 1972. Like many of the Internet inventors, Tomlinson worked for Bolt Beranek and Newman (BBN) as an ARPANET contractor. He picked the “@” symbol from the computer keyboard to denote sending messages from one computer to another. So then, for anyone using Internet standards, it was simply a matter of nominating name-of-user@name-of-the-computer. Internet pioneer Jon Postel...was one of the first users of the new system, and is credited with describing it as a ‘nice hack’. It certainly was, and it has lasted to this day.

## The Internet

The original ARPANET grew from a network for government agencies and universities into the more universally available Internet we know today. “The Internet was based on the idea that there would be multiple independent networks of rather arbitrary design. This began with the ARPANET as the pioneering packet switching network, but soon came to include packet satellite networks, ground-based packet radio networks and other networks.¹²³

120 Barry M. Leiner et. al. Op. cit.

121 Ibid.

- This can be seen at http://sloan.stanford.edu/MouseSite/1968Demo.html. It is definitely worth an hour of your time.

122 Ian Peter. 2011. “The History of Email”. Net History. Retrieved 7/27/2011 from http://www.nethistory.info/History of the Internet/email.html.

The Network Control Protocol (NCP), initially used, eventually proved inadequate to the job, however, since packets could be lost.

In the early 1970s Bob Kahn of BBN “decided to develop a new version of the protocol which could meet the needs of an open-architecture network environment. While NCP tended to act like a device driver from the perspective of each computer, the new protocol would be more like a communications protocol.

“Four ground rules were critical to Kahn’s early thinking:

- Each distinct network would have to stand on its own and no internal changes could be required to any such network to connect it to the Internet.
- Communications would be on a best effort basis. If a packet didn’t make it to the final destination, it would shortly be retransmitted from the source.
- Black boxes would be used to connect the networks; these would later be called gateways and routers. There would be no information retained by the gateways about the individual flows of packets passing through them, thereby keeping them simple and avoiding complicated adaptation and recovery from various failure modes.
- There would be no global control at the operations level.”¹²⁴

“In May 1974, the Institute of Electrical and Electronic Engineers (IEEE) published a paper entitled ‘A Protocol for Packet Network Interconnection’ “¹²⁵ The paper’s authors, Vint Cerf and Bob Kahn, described an internetworking protocol for sharing resources using packet-switching among the nodes.

A central control component of this model was the “Transmission Control Protocol (TCP)” that incorporated both connection-oriented links and datagram services between hosts. The monolithic Transmission Control Program was later divided into a modular architecture consisting of the Transmission Control Protocol at the connection-oriented layer and the Internet Protocol (IP) at the internetworking (datagram) layer. The model became known informally as TCP/IP, although formally referenced as the Internet Protocol Suite.¹²⁵

From this came the concept of the IP Address. This is a unique number that identifies each node on the network (computer, printer, or other piece of equipment). Initially (in the version called “IPv4”) the address was 32 bits long, providing for the ability to address approximately 4 billion (actually 4.3×10⁹) nodes. With the explosive growth of the World Wide Web, this is not enough. Currently, a new version, IPv6 will use 128 bits, which will provide for 3.4×10³⁸ nodes.⁺

During the 1970s, numerous networks were developed by various government agencies and universities. On January 1, 1983, however, all hosts were required to simultaneously convert from NCP to TCP/IP “or be left having to communicate via rather ad-hoc mechanisms.” This transition was carefully planned within the community over several years before it actually took place and went surprisingly smoothly.⁺

“Thus, by 1985, the Internet was already well established as a technology supporting a broad community of researchers and developers, and was beginning to be used by other communities for daily computer communications. Electronic mail was being used broadly across several communities, often with different systems, but interconnection between

♠ “The term packet applies to any message formatted as a packet, while the term datagram is generally reserved for packets of an “unreliable” service. An “unreliable” service does not notify the user if delivery fails.” [Wikipedia, “Datagram”]

126 Wikipedia. 2011. “Internet Protocol”. Retrieved 7/29/2011 from http://en.wikipedia.org/wiki/Internet_Protocol#Version_history

♠ As of 2011, this is still being implemented.

♠ It did result in a large distribution of buttons saying “I survived the TCP/IP transition”.
