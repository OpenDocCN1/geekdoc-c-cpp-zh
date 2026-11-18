
the Web is self-documenting. Information about what is on the Web, how it is organized, and how it can be used is everywhere on the Web.

## HYPERTEXT CONTENT AND ONLINE MEDIA

Content is everything. Online, it is HTML markup that tells your browser what that content means and how to present it to you. The concept of markup comes from traditional print publishing, in which a writer supplies the content, with which an editor then marks up with instructions for the printer, specifying the layout and typography of the work. The printer, following the markup, typesets the pages and reproduces copies for distribution.

With the Web and HTML, the author and the editor are often the same person. The work, or content, lives in a linked set of HTML files on a web server. The content is not distributed in discrete copies, as in the print publication model. Instead, copies of web pages are served in response to user requests. The information returned by the web server is processed by the user’s browser to display a web page in a window or tab.

Often the content of a web page does not reside in an HTML file but is generated dynamically by the web server from information stored in a database, using templates to produce web pages. It is common for web pages to encompass resources from other servers. That is, a request a browser sends to a web server may result in that web server making requests of other servers. These distinctions, however, are immaterial to the user’s browser. It just downloads whatever the web server provides without caring how that content was created or who marked it up.

The technological concepts are simple: an open exchange of data and information about that data (metadata), including content and markup. As a connected world of places to visit, the Web is more than a metaphor. The language of the Web, including verbs such as surf, browse, visit, search, explore, and navigate, and nouns such as site, home page, destination, gateway, and forum, creates a very real experience of being someplace.

## UNIFORM RESOURCE LOCATORS (URLs)

How does a browser know what to request of a web server? How does your browser know which web server, of the millions in the world, to ask? The answer, as you’ve probably guessed, is links! A link is a reference, embedded in the content of a document, to another resource on the Web. This is the essence of hypertext media.

The destination of a link is given by a string of characters called a **Uniform Resource Locator** (URL). A special bit of HTML markup, called the anchor element, makes this portion of text, or that image or those buttons, “active.” When you click one, your browser requests a new document from the web server identified in the URL.

In addition to links, URLs are used in HTML to load images, video, and other online media into a page; to apply stylesheets and create pop-up windows; and to specify where form input should be sent. In HTML a URL can be in partial form, often called a relative URL. A browser fills in any missing parts of the URL from the corresponding parts of the current page’s URL to create a full URL. This neat trick makes it easy to relocate a website. A full URL starts with the protocol to use for the transfer. The URL design is universal and can reference other Internet things besides Web resources. We will go into more detail later. For now, suffice it to say that the Web’s protocol is HyperText Transport Protocol, abbreviated as “http” or “https” when used in a URL. The “s” means that a secure (that is, encrypted) connection is made to the web server so that nobody eavesdropping on the connection between your browser and the web server can steal anything important, such as a credit card number. Otherwise, the https protocol works the same way as http. By having secure transactions at the protocol level, web page authors and developers can write HTML that works in either environment.

The web server address comes after the protocol designation. Following that, the path to the file or resource is given. (There’s more, but this will do for now.) Thus, when you click a link whose defining anchor element contains a URL, such as http://www.google.com/about.html, your browser understands this as a request to open a connection to the Internet server, www.google.com, using the HTTP protocol and to get the resource, about.html.

Of course, you do not always have to click a link or button to get somewhere on the Web. You can just type a portion of a URL into the location window at the top of your browser, and you are taken there. Alternatively, you can open an HTML file from your local computer. (Web developers commonly do this when working on a website.)

## WEB BROWSERS AND SERVERS

As intelligent as Web browsers currently are, web servers are smarter still. A single web server can host hundreds of different websites, manage many different types of content, read/write information from/to databases, and speak multiple languages, both human and artificial. A web server knows who you are (to be precise, it knows the Internet address of your computer and what browser is being used), it keeps track of each request you make, and it logs whether it was able to comply with the request.

The Web has a client/server architecture, as illustrated in Figure 1.3. Most Internet protocols are client/server, including File Transfer Protocol (FTP), email, and many online games. A web server is a computer that resides on a rack somewhere, or is tucked into a back closet, patiently waiting for a client program to send it a request it can fulfill. As far as the web server is concerned, anything that sends it a request is considered an important client. In Web-speak, the client programs are called user agents. Web browsers are the most important user agents. Robots, or “bots” as they are sometimes called, are another kind.

![](img/0ebe22efbc8b3f8cbe6a83ceaf542486_24_0.png)

### Figure 1.3: The Web's client/server architecture

Widgets can also be user agents. Loosely defined, a widget is a small computer program. It is packaged so that it can be easily installed as an extension of a larger computer program, such as a web browser or mobile device, and it runs in its user interface. A widget can, in response to a mouse click or other user action, send requests to web servers just like browsers and robots do. Unlike robots running on large servers, organizing large masses of information, a widget typically uses the returned information to update the content in a specific page element.

Widgets come in many varieties and are rarely harmful. They run within the browser's security setup and are generally isolated from your computer's file system. However, they can cause trouble if they are not well written. The problems include messing up the display of a web page, using up too much of the browser resources, or even causing a browser to crash.

Any stand-alone computer application or software program that exchanges information over the Web (Twitter clients, for example) is a user agent. So are the automatic software update programs that come with computer operating systems. So is the online Help feature of Microsoft Word or, for that matter, an Xbox, Nintendo, or PlayStation game console. Many of the apps on a modern smartphone are user agents, sending requests to web servers and using the returned information to do something useful or keep you informed.

Every web browser must provide three basic functions:
- It must provide a control interface for human users;
- it must exchange information with other computers; and
- it must interpret HTML and render a web page.

We are primarily interested in this last function—how HTML is understood by a browser and how that determines what is seen on the page. Many browser makers use the same open source, HTML rendering engines and differ mostly in their user interfaces. As a result, only four browser types cover most Web surfing: Internet Explorer, Mozilla (Firefox, Flock), Webkit (Safari, Chrome), and everything else (mobile phone browsers, legacy versions of IE, and Internet appliances).

As with browsers, several different web servers are in use today, hosting nearly a quarter billion websites in total. By far the most popular web server, according to a November 2009 survey by Netcraft, is Apache, an open-source product from the Apache Foundation. It hosts about half of all sites worldwide. The next most popular web server is the Internet Information Server (IIS) from Microsoft, with about one-third of the market. The remaining web servers are Google Web Server (GWS), which the company uses internally to host its massive search engine and user sites; nginx (pronounced “engine X”), a free, lightweight, high-performance server written by Igor Sysoev; and Qzone, a Chinese web server used by QQ.com to host upward of 20 million blogs under its domain.

When a web server receives a request from a user agent, all it has to do is figure out which file to return. Actually, it is a bit more complicated than that. Apache, for example, has a modular structure with “hooks” that allow a systems administrator to include custom components. Apache analyzes
