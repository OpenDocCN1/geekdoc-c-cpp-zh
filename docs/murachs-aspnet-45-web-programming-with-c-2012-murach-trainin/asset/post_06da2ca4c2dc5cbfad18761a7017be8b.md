
## How static web pages are processed

A static web page like the one in figure 1-3 is a web page that doesn't change each time it is requested. This type of web page is sent directly from the web server to the web browser when the browser requests it. You can spot static pages in a web browser by looking at the extension in the address bar. If the extension is .htm or .html, the page is a static web page.

The diagram in this figure shows how a web server processes a request for a static web page. This process begins when a client requests a web page in a web browser. To do that, the user can either enter the URL of the page in the browser's address bar or click a link in the current page that specifies the next page to load.

In either case, the web browser builds a request for the web page and sends it to the web server. This request, known as an HTTP request, is formatted using the HyperText Transfer Protocol (HTTP), which lets the web server know which file is being requested.

When the web server receives the HTTP request, it retrieves the requested file from the disk drive. This file contains the HTML (HyperText Markup Language) for the requested page. Then, the web server sends the HTML back to the browser as part of an HTTP response.

When the browser receives the HTTP response, it renders (translates) the HTML into a web page that is displayed in the browser. Then, the user can view the content. If the user requests another page, either by clicking a link or entering another URL into the browser's address bar, the process begins again.

## A static web page

![](img/5851b0288f4f8850a77a096ee3768af3_30_0.png)

## How a web server processes a static web page

![](img/5851b0288f4f8850a77a096ee3768af3_30_1.png)

## Description

- Hypertext Markup Language (HTML) is used to design the pages of a web application.
- A static web page is built from an HTML document that's stored on the web server and doesn't change. The file names for static web pages usually have .htm or .html extensions.
- When the user requests a static web page, the browser sends an HTTP request to the web server that includes the name of the file that's being requested.
- When the web server receives the request, it retrieves the HTML for the web page and sends it back to the browser as part of an HTTP response.
- When the browser receives the HTTP response, it renders the HTML into a web page that is displayed in the browser.

## How dynamic web pages are processed

A dynamic web page like the one in figure 1-4 is a page that's created by a program on an application server. This program uses the data that's sent with the HTTP request to generate the HTML that's returned to the server. In this example, the HTTP request included the product code. Then, the program retrieved the data for that product from a database server, including the path to the photo for the product.

The diagram in this figure shows how a web server processes a dynamic web page. The process begins when the user requests a page in a web browser. To do that, the user can click a link that specifies the dynamic page to load or click a button that submits a form that contains the data that the dynamic page should process.

In either case, the web browser builds an HTTP request and sends it to the web server. This request includes whatever data the application needs for processing the request. If, for example, the user has entered data into a form, that data will be included in the HTTP request.

When the web server receives the HTTP request, the server examines the file extension of the requested web page to identify the application server that should process the request. The web server then forwards the request to that application server.

Next, the application server retrieves the appropriate program. It also loads any form data that the user submitted. Then, it executes the program. As the program executes, it generates the HTML for the web page. If necessary, the program will also request data from a database server and use that data as part of the web page it is generating.

When the program is finished, the application server sends the dynamically generated HTML back to the web server. Then, the web server sends the HTML back to the browser in an HTTP response.

When the web browser receives the HTTP response, it renders the HTML and displays the web page. Note, however, that the web browser has no way to tell whether the HTML in the HTTP response was for a static page or a dynamic page. It just renders the HTML.

When the page is displayed, the user can view the content. Then, when the user requests another page, the process begins again. The process that begins with the user requesting a web page and ends with the server sending a response back to the client is called a round trip.

When you build ASP.NET applications, Internet Information Services (IIS) is used for the web server, and ASP.NET is used for the application server. You're also likely to use Microsoft's SQL Server for the DBMS (database management system).

## A dynamic web page

![](img/5851b0288f4f8850a77a096ee3768af3_32_0.png)

## How a web server processes a dynamic web page

![](img/5851b0288f4f8850a77a096ee3768af3_32_1.png)

## Description

- A dynamic web page is a web page that's generated by a program running on a server.
- When a web server receives a request for a dynamic web page, it looks up the extension of the requested file and passes the request to the appropriate application server for processing.
- When the application server receives the request, it runs the appropriate program. Often, this program uses data that's sent in the HTTP request to get related data from a database management system (DBMS) running on a database server.
- When the application server finishes processing the data, it generates the HTML for a web page and returns it to the web server. Then, the web server returns the HTML to the web browser as part of an HTTP response.
- The process that starts when a client requests a page and ends when the page is returned to the browser is called a round trip.
- When you build ASP.NET applications, Internet Information Services (IIS) is used for the web server and ASP.NET is used for the application server.

## An introduction to ASP.NET development

In the topics that follow, you'll be introduced to the five ways to develop ASP.NET applications, the three types of development environments you can work in, and more.

## Five ways to develop ASP.NET applications

Figure 1-5 summarizes the five ways that you can develop ASP.NET applications when you use Visual Studio 2012. That is likely to be four more than you need.

ASP.NET Web Forms were introduced in 2002. They were a replacement for ASP (Active Server Pages), which was now called Classic ASP. In contrast to ASP.NET Web Forms let you work with a design model like the one for Windows Forms.

The primary focus of ASP.NET is Rapid Application Development (RAD). ASP.NET accomplishes this by letting web developers work with server controls on a design surface. Then, ASP.NET converts the server controls to HTML. Today, 70% or more of ASP.NET development is done with Web Forms, and that's how you'll learn to develop web applications in this book.

In recent years, though, Microsoft added ASP.NET MVC to its web development offerings. It provides a way to implement the Model-View-Controller (MVC) pattern that offers improved separation of concerns and unit testing.

Separation of concerns refers to breaking an application into components so each one deals with a single concern. For example, one component can be responsible for communicating with the database, another for presenting information to users, and so on. This enables code reuse, limits the number of places a change needs to be made, and lets more than one person work on an application at the same time.

Unit testing refers to a process in which blocks of code are used to test whether other blocks of code do what they're supposed to do. This leads to more thorough testing because the unit tests can be run each time a change is made to the code.

Because the benefits of ASP.NET MVC are compelling, about 30% of ASP.NET web development is done with MVC. On the other hand, MVC development is more difficult than Web Forms development, and MVC isn't designed for Rapid Application Development. As a result, MVC is used primarily for large, commercial applications that are developed by teams, and Web Forms are used for most other applications.

The other three ways to develop ASP.NET applications that are presented in this figure have limited use. That's why they aren't presented in this book.
