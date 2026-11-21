
## 1

## An introduction to ASP.NET programming

This chapter introduces you to the basic concepts of web programming and ASP.NET. Here, you’ll learn how web applications work and what software you need for developing ASP.NET web applications. You’ll also see how the HTML code for a web form is coordinated with the C# code that makes the web form work the way you want it to. When you finish this chapter, you’ll have the background that you need for learning how to develop ASP.NET web applications with Visual Studio 2015.

- An introduction to web applications ........................4
- Two pages of a Shopping Cart application ....................4
- The components of a web application ........................6
- How static web pages are processed............................8
- How dynamic web pages are processed..........................10
- An introduction to ASP.NET development....................12
- The two main ASP.NET technologies...........................12
- The two main types of Web Forms projects....................12
- Three environments for developing ASP.NET applications .....14
- The components of the .NET Framework........................16
- How state is handled in ASP.NET applications................18
- How an ASP.NET application works ........................20
- The user interface for the Future Value application.........20
- The files used by the Future Value application .............22
- The aspx code for the Default form..........................24
- The C# code for the Default form ...........................26
- Perspective ............................................28

## An introduction to web applications

A web application consists of a set of web pages that are generated in response to user requests. The Internet has many different types of web applications, such as search engines, online stores, auctions, news sites, social sites, and games.

## Two pages of a Shopping Cart application

Figure 1-1 shows two pages of an ASP.NET web application. In this case, the application is for an online store that lets users purchase Halloween products, including costumes, masks, and decorations. In chapter 4, you'll learn how to build this application.

The first web page in this figure is used to display information about the products that are available from the Halloween store. To select a product, you use the drop-down list that's below the banner at the top of the page. Then, the page displays information about the product including a photo, short and long descriptions, and the product's price. The application gets the data for these pages from a database.

If you enter a quantity in the text box near the bottom of the page and click the Add to Cart button, the second page in this figure is displayed. This page lists the contents of your shopping cart and provides several buttons that let you remove items from the cart, clear the cart, return to the previous page to continue shopping, or proceed to a checkout page.

Of course, the complete Halloween Superstore application also contains other pages. For example, if you click the Check Out button in the second page, you're taken to a page that lets you enter the information for completing the order. As you go through this book, you'll learn how to add other pages to this application.

## The Order page of a Shopping Cart application

![](img/5cb033197cf93d63092d2de16fc45438_26_0.png)

## The Cart page of a Shopping Cart application

![](img/5cb033197cf93d63092d2de16fc45438_26_1.png)

Figure 1-1 Two pages of a Shopping Cart application

## The components of a web application

The diagram in figure 1-2 shows that web applications consist of *clients* and a *web server*. The clients are the computers, tablets, and mobile devices that use the web applications. They access the web pages through programs known as *web browsers*. The web server holds the files that make up the pages of a web application.

A *network* is a system that allows clients and servers to communicate. The *Internet* is a large network that consists of many smaller networks. In a diagram like the one in this figure, the “cloud” represents the network or Internet that connects the clients and servers.

Networks can be categorized by size. A *local area network (LAN)* is a small network of computers that are near each other and can communicate with each other over short distances. Computers in a LAN are typically in the same building or adjacent buildings. This type of network is often called an *intranet*, and it can run web applications that are used throughout a company.

In contrast, a *wide area network (WAN)* consists of multiple LANs that have been connected. To pass information from one client to another, a router determines which network is closest to the destination and sends the information over that network. A WAN can be owned privately by one company or it can be shared by multiple companies.

An *Internet service provider (ISP)* is a company that owns a WAN that is connected to the Internet. An ISP leases access to its network to companies that need to be connected to the Internet. When you develop production web applications, you will often implement them through an ISP.

To access a web page from a browser, you can type a *URL (Uniform Resource Locator)* into the browser’s address area and press Enter. The URL starts with the *protocol*, which is usually HTTP. It is followed by the *domain name* and the folder or directory *path* to the file that is requested. If the file name is omitted in the URL, the web server looks for a default file in the specified directory. The default files usually include index.html, index.htm, default.html, and default.htm.

## The components of a web application

![](img/5cb033197cf93d63092d2de16fc45438_28_0.png)

## The components of an HTTP URL

![](img/5cb033197cf93d63092d2de16fc45438_28_1.png)

## Description

- A web application consists of clients, a web server, and a network.
- The *clients* use programs known as *web browsers* to request web pages from the web server. Today, the clients can be computers, smart phones, or tablets.
- The *web server* returns the pages that are requested to the browser.
- A *network* connects the clients to the web server.
- To request a page from a web server, the user can type the address of a web page, called a *URL*, or *Uniform Resource Locator*, into the browser’s address area and then press the Enter key.
- A URL consists of the *protocol* (usually, HTTP), *domain name*, *path*, and file name. If you omit the protocol, HTTP is assumed. If you omit the file name, the web server will look for a file named index.html, index.htm, default.html, or default.htm.
- An *intranet* is a *local area network* (or *LAN*) that connects computers that are near each other, usually within the same building.
- The *Internet* is a network that consists of many *wide area networks* (*WANs*), and each of those consists of two or more LANs. Today, the Internet is often referred to as “the Cloud”, which implies that you don’t have to understand how it works.
- An *Internet service provider* (*ISP*) owns a WAN that is connected to the Internet.

## How static web pages are processed

A static web page like the one in figure 1-3 is a web page that doesn’t change each time it is requested. This type of web page is sent directly from the web server to the web browser when the browser requests it. You can spot static pages in a web browser by looking at the extension in the address bar. If the extension is .htm or .html, the page is probably a static web page.

The diagram in this figure shows how a web server processes a request for a static web page. This process begins when a client requests a web page in a web browser. To do that, the user can either enter the URL of the page in the browser’s address bar or click a link in the current page that specifies the next page to load.

In either case, the web browser builds a request for the web page and sends it to the web server. This request, known as an HTTP request, is formatted using the HyperText Transfer Protocol (HTTP), which lets the web server know which file is being requested.

When the web server receives the HTTP request, it retrieves the requested file from the disk drive. This file contains the HTML (HyperText Markup Language) for the requested page. Then, the web server sends the HTML back to the browser as part of an HTTP response.

When the browser receives the HTTP response, it renders (translates) the HTML into a web page that is displayed in the browser. Then, the user can view the content. If the user requests another page, either by clicking a link or entering another URL into the browser’s address bar, the process begins again.
