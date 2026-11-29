
## 1.2.2 URLs and DNS

### DNS

A global mapping between human-readable names and IP addresses for web servers.

While IP addresses used by TCP/IP uniquely identify the computers on the Internet, they're not easy for people to remember. To help with this problem, a layer called the **Domain Name System (DNS)** was created. DNS allows the user to type in a plain text name for a web server, and the system will look up the IP address for that web server and connect to it.

Such a plain text name for a web server is called a **host name**. (Several host names, such as images.google.com and mail.google.com, can exist within one overall domain name, such as google.com.) Businesses and other users can purchase domain names for their own sites, so that users across the Internet will be able to type a host name into their browser and connect to the company's site. A known set of main servers act as the **root DNS servers** that provide name / IP address mapping for the rest of the Internet.

DNS allows the user to type in a plain text name for a web server, and the system will look up the IP address for that web server and connect to it.

A host name becomes part of a larger string of text that the user types into their web browser to request a particular web site or document. This larger string is called a uniform resource locator or **URL**. A URL contains a complete description of a particular document on the Web. For example:

```
http://www.aw-bc.com/info/regesstepp/index.html
```

protocol host path

A URL begins with a protocol such as **http**, **ftp**, or **mailto** (email). A URL also contains a host name, followed by a path to a file or document on that web server.

Many host names begin with **www**, but this is merely by convention and is not required nor part of any technical standard. The suffix that ends a domain name, such as **.com** or **.org**, is called a **top-level domain**. Top-level domains roughly organize web sites by geography, type of organization, and content, such as **.com** (commercial), **.edu** (educational), **.gov** (governmental site), **.fr** (France), **.cn** (China), **.au** (Australia), and so on.

One problem with top-level domains is that the **.com** suffix has perhaps become too popular for its own good. Many web users believe that every site's name must end with **.com**. This is related to the rapid rise in popularity of the web in the late 1990s, often called the **dot-com boom**. During the boom, many sites purchased **.com** domain names even though they were not used for commercial purposes. This is when most people discovered and starting using the web, so most people assume **.com** is the only legal suffix.

URLs can optionally contain other information. For example, a URL can end with an **anchor** specifying to jump to a particular place within the document. A URL can also specify which TCP port to use to connect to the server. (If the port is omitted, the browser uses the standard web port of 80.) The following URLs demonstrate these features:

```
http://www.textpad.com/download/index.html#downloads
```

anchor

```
http://www.cs.washington.edu:8080/secret/money.txt
```

port

URLs can be more complex than this, including passing information called query string parameters, but we'll discuss this in a later chapter.

## 1.2.3 Hypertext Transfer Protocol (HTTP)

TCP is a powerful protocol, but the World Wide Web adds yet another layer on top of TCP to aid in the fetching and viewing of web pages. The Hypertext Transfer Protocol (or HTTP for short) is a set of commands that a computer can send to a server to request files. HTTP commands include:

- GET: Requests a specific file or resource from the server.
- POST: Submits information to the server.
- PUT: Uploads a file to the server.
- HEAD: Requests information about a file from the server, but not the file's entire contents.

When you request a page in your web browser, the browser sends a GET message to the appropriate web server. The server sends back the page, and your browser displays it. To illustrate that web browsers are not all that magical, we can actually simulate the behavior of a web browser from a dumb terminal. If you open a Command Prompt (Windows) or Terminal (Mac or Linux), you can type commands such as those shown in Example 1.1 to fetch web pages; the terminal prompt is represented by $; the commands typed by the user appear in bold.

```
$ telnet www.cs.washington.edu 80
Trying 128.208.3.88...
Connected to 128.208.3.88 (128.208.3.88).
Escape character is '^]'.
GET /index.html
<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.0 ...">
<html><title>University of Washington Computer Science</title>
...
</body></html>
Connection closed by foreign host.
```

### Example 1.1 Telnet session to fetch a web page

The first command runs the primitive terminal program telnet and tells it to connect to the web server at URL www.cs.washington.edu on TCP port 80. Once the connection is made, we type an HTTP GET command to retrieve the document named /index.html. The text of this document (shortened by ...) above is sent back to our terminal, then the server disconnects us.

HTTP is called a stateless protocol, there is no persistent connection between the computer and the web server. A computer requests a document, and the server sends it back. If the computer and server want to engage in a more long-lived communication (such as logging in to an e-commerce site and purchasing items), this must be simulated through other advanced web technologies we'll learn about later in this book.

When you request a document from a web server, it sends this document back to you (if it exists), along with a number called an HTTP status code. The HTTP status code is an indication of whether your request was successful. You have probably seen some of these status codes while browsing the web. Several common HTTP status codes are shown in Table 1.2.

### Table 1.2 Common HTTP status codes

| Code | Meaning |
| --- | --- |
| 200 | OK |
| 301-303 | The page has moved (temporarily or permanently) |
| 403 | You are forbidden to access this page |
| 404 | Page not found |
| 500 | The server experienced an internal error |

The error code doesn't show up on the screen in our telnet example above, but if an error code other than 200 (OK) comes back, your browser will display an error message, as shown in Figure 1.3.

![](img/b9238616310716971170a44e5b96fc70_27_0.png)

### Figure 1.3 HTTP error 404 in browser

Some web sites display elaborate or funny error messages on 404 Not Found errors, such as homestarrunner.com. Try going to that site and typing in a bogus page URL, and see what happens.

### MIME Types

There are many types of data that are transmitted over the Internet, including text, images, audio, video, and more. Many web protocols categorize each type of data using a two-part identifier called a MIME type (or Internet media type). Every MIME type consists of a broad category type and a subtype separated by a slash / character. For example, the MIME type image/jpeg represents JPEG images, usually stored in .jpg files.

Table 1.3 lists several common MIME types. More complete lists of MIME types can be found in the References section of this chapter. You do not need to know about MIME types to do basic web programming, but occasionally you will need to specify a resource's MIME type in order to access it. For example, when we link web pages to style information and script code, we will specify the MIME types for the CSS and JavaScript languages.

### Table 1.3 Common MIME types

| MIME type | File extension(s) | Description |
|---|---|---|
| application/octet-stream | .exe | executable programs |
| audio/mpeg | .mp3, .mpg | MPEG or MP3 music |
| image/gif | .gif | GIF images |
| image/jpeg | .jpg | JPEG images |
| image/png | .png | PNG images |
| multipart/form-data | | web form data |
| text/css | .css | style sheets |
| text/html | .html, .htm, .php | web pages |
| text/javascript | .js | JavaScript programs |
| text/plain | .txt | plain text data |
| text/xml | .xml | XML formatted data |
| video/quicktime | .qt, .mov | Apple QuickTime movie |

## 1.2.4 Languages of the Web

There are a large number of programming and document description languages used to describe and format the content on the Web. Among these are:

- Hypertext Markup Language (HTML): used for writing web pages
- Cascading Style Sheets (CSS): supplies stylistic info to web pages
- PHP Hypertext Processor (PHP): allows the web server to generate pages dynamically (one of many server-side languages including Java, Ruby on Rails, ASP.NET, Python, and others)
- JavaScript (JS): allows interactive and programmable web pages
- Extensible Markup Language (XML): allows organizing and formatting data
- Structured Query Language (SQL): allows interaction with databases

The remainder of this textbook will be devoted to learning the preceding languages at an introductory level, so that we can create rich and interactive web sites and applications.

## Self-Check

- 7. Name three major web browsers and one major web server program used today. Why does a web site designer need to care about the different browsers used by visitors to the site?
- 8. What would be the correct URL to download the file coralize.js from the folder /bin/bookmark/ on the server www.coralcdn.org.nvd.net on port 8080?
- 9. What is the difference between an HTTP GET and POST request?
- 10. What does an HTTP error 403 mean? Why might you see an HTTP error 500?
