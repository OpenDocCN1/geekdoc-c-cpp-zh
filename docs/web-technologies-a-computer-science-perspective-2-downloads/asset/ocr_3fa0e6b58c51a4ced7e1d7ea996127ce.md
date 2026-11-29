| Scheme Name | Example URL | Type of Resource |
| :--- | :--- | :--- |
| ftp | ftp://ftp.example.org/pub/afile.txt | File located on FTP server |
| telnet | telnet://host.example.org/ | Telnet server |
| mailto | mailto:someone@example.org | Mailbox |
| https | https://secure.example.org/sec.txt | Resource on web server supporting encrypted communication |
| file | file:///C:/temp/localFile.txt | File accessible from machine processing this URL |

So it makes sense to associate information regarding this book, such as bibliographic data, with its ISBN. In fact, this book has an associated URN, which can be written as follows:

```
urn:ISBN:0-1404-4417-3
```

The URI for a URN always consists of three colon-separated parts, as illustrated here. The first part is the scheme name, which is always urn for a URN-type URL. The second part is the namespace identifier, which in this example is ISBN. Other currently registered URN namespace identifiers along with pointers to documentation for each are listed at [IANA-URNS]. The third part is the namespace-specific string. The exact format and meaning of this string varies with the namespace. In this example it represents the ISBN of a book and has a format defined by the documentation linked to at [IANA-URNs].

We will have more to say about URLs, particularly those with an http scheme, in Section 1.6. For now, we will complete our coverage of the HTTP request start line by examining the first part, the request method.

# 1.4.4 Request Method

The standard HTTP methods and a brief description of each are shown in Table 1.2. The method part of the start line of an HTTP request must be written entirely in uppercase letters, as shown in the table. In addition to the methods shown, the HTTP/1.1 standard defines a CONNECT method, which can be used to create certain types of secure connections. However, its use is beyond our scope and therefore will not be discussed further here.

The primary HTTP method is GET. This is the method used when you type a URL into the Location bar of your browser. It is also the method that is used by default when you click on a link in a document displayed in your browser and when the browser downloads images for display within an HTML document. The POST method is typically used to send information collected from a form displayed within a browser, such as an order-entry form, back to the web server. The other methods are not frequently used by web developers, and we will therefore not discuss them further here.