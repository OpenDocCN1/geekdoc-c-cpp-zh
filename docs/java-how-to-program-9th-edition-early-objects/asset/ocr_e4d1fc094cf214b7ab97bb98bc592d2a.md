ented service (p. 1119). The protocol used for transmission is the popular TCP (Transmission Control Protocol; p. 1119).

+   With datagram sockets (datagram socket), individual packets of information are transmitted. UDP (User Datagram Protocol; p. 1119) is a connectionless service that does not guarantee that packets will not be lost, duplicated or arrive out of sequence.

# Section 27.2 Manipulating URLs

+   The HTTP protocol (p. 1120) uses URLs (p. 1120) to locate data on the Internet. Common URLs represent files or directories and can represent complex tasks such as database lookups and Internet searches. A URL that represents a website or web page is called a URL (p. 1120).

+   Applet method getAppletContext (p. 1124) returns an AppletContext (p. 1120) that represents the browser in which the applet is executing. Applet method showDocument (p. 1120) receives a URL and passes it to the AppletContext, which displays the corresponding web resource. A second version of showDocument enables an applet to specify the target frame (p. 1124) in which to display a web resource.

# Section 27.3 Reading a File on a Web Server

+   JEditorPane (p. 1125) method setPage (p. 1127) downloads the document specified by its argument and displays it.

+   Typically, an HTML document contains hyperlinks that link to other documents on the web. If an HTML document is displayed in an undeditable JEditorPane and the user clicks a hyperlink (p. 1127), a HyperlinkEvent (p. 1125) occurs and the HyperlinkListeners are notified.

+   HyperlinkEvent method getEventType (p. 1127) determines the event type. HyperlinkEvent contains nested class EventType (p. 1127), which determines event types ACTIVATED, ENTERED and EXITED. HyperlinkEvent method getURL (p. 1127) obtains the URL represented by the hyperlink.

# Section 27.4 Establishing a Simple Server Using Stream Sockets

+   Stream-based connections (p. 1119) are managed with Socket objects (p. 1128).

+   A ServerSocket object (p. 1128) establishes the port (p. 1128) where a server (p. 1119) waits for connections from clients (p. 1119). ServerSocket method accept (p. 1128) waits indefinitely for a connection from a client and returns a Socket object when a connection is established.

+   Socket methods getOutputStream and getInputStream (p. 1129) get references to a Socket's OutputStream and InputStream, respectively. Method close (p. 1129) terminates a connection.

# Section 27.5 Establishing a Simple Client Using Stream Sockets

+   A server name and port number (p. 1128) are specified when creating a Socket object to enable it to connect a client to the server. A failed connection attempt throws an IOException.

+   InetAddress method getByName (p. 1142) returns an InetAddress object (p. 1136) containing the IP address of the specified computer. InetAddress method getLocalHost (p. 1142) returns an InetAddress object containing the IP address of the local computer executing the program.

# Section 27.7 Datagrams: Connectionless Client/Server Interaction

+   Connection-oriented transmission is like the telephone system—you dial and are given a connection to the telephone of the person with whom you wish to communicate. The connection is maintained for the duration of your phone call, even when you aren't talking.

+   Connectionless transmission (p. 1142) with datagrams is similar to mail carried via the postal service. A large message that will not fit in one envelope can be broken into separate message pieces that are placed in separate, sequentially numbered envelopes. All the letters are then mailed at once. They could arrive in order, out of order or not at all.