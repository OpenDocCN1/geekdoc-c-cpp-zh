You can read more about the creation of the Internet at the Internet Society's A Brief History of the Internet site, linked in the References section of this chapter.

# 1.1.2 People and Organizations

Who's in charge of the Internet? The simple answer is that nobody runs the whole show: This is one of the most appealing features of the Internet: The lack of centralized control. However, we do want some level of standardization and consistency across the Internet, and several organizational and standardization groups have been formed to aid in this process.

The Internet Engineering Task Force (IETF) creates specifications for its protocol standards, governing the way information is exchanged on the Internet. An IETF standardization document is often called a Request for Comments or RFC for short. The Internet Corporation for Assigned Names and Numbers (ICANN) controls web domain names and IP addresses. The World Wide Web Consortium (or W3C), headed by the same Tim Berners-Lee who created the original Web, provides recommendations for web standards for the various web programming languages and how web pages should look in browsers.

# 1.1.3 Technologies

A key idea behind the Internet is that it works in layers. A typical Internet application such as a web browser or instant messenger sends data that goes through layers of hardware and software such as the following:

+   - a physical layer of devices such as Ethernet cables, fiber-optic lines, or modems
+   - a data link layer allowing those devices to talk directly to each other, such as Ethernet protocol, wireless ("wifi") protocols, or DSL's point-to-point protocol (PPP)
+   - a network or Internet layer represented by the Internet Protocol (IP)
+   - a transport layer that adds features to the network layer, such as TCP or UDP
+   - an application layer that implements the specific communication for this kind of program, such as HTTP (web), POP3/IMAP (email), SSH, FTP, etc.

In this section we'll look briefly at the last three of these layers to understand how Internet communication occurs.

# Internet Protocol (IP)

The Internet Protocol, or IP for short, is the underlying system of communication for all data sent across the Internet. It is a simple protocol for one computer to send packets of data to another.

A major aspect of any protocol is the issue of addressing. That is, how do I specify to whom I want to send my message? IP deals with addressing by giving every computer on the Internet a unique 32 bit ID number called an IP address. To a computer, an IP address is just a large integer, but when written out for people to read, an IP address is often broken into four smaller integers between 0 and 255, such as 145.10.34.3. The 32 bits of the address are divided into 4 groups of 8 bits; 8 bits of binary data can represent 2^8 = 256 different unique integers, so each of the four parts of an IP address is a number between 0 and 255.

IP address
A 32-bit number identifying a computer on a network using the IP protocol.