
## Networking

### WHAT'S IN THIS CHAPTER?

- Downloading files from the web
- Using the WebBrowser control in a Windows Forms application
- Manipulating IP addresses and performing DNS lookups
- Socket programming with TCP, UDP, and socket classes

### WROX.COM CODE DOWNLOADS FOR THIS CHAPTER

The wrox.com code downloads for this chapter are found at http://www.wrox.com/remtitle.cgi?isbn=1118314245 on the Download Code tab. The code for this chapter is divided into the following major examples:

- BasicWebClient
- Browser
- DnsLookup
- SocketClient
- SocketServer
- TcpSend
- TcpReceive
- ViewHeaders
- WebSocketSample

### NETWORKING

This chapter takes a fairly practical approach to networking, mixing examples with a discussion of the relevant theory and networking concepts as appropriate. This chapter is not a guide to computer networking but an introduction to using the .NET Framework for network communication.

You will learn how to use the WebBrowser control in a Windows Forms environment, and why it can make some specific Internet access tasks easier to accomplish. However, the chapter starts with the simplest case: sending a request to a server and storing the information sent back in the response.

This chapter covers facilities provided through the .NET base classes for using various network protocols, particularly HTTP and TCP, to access networks and the Internet as a client. It covers some of the lower-level means of getting at these protocols through the .NET Framework. You will also find other means of communicating via these items using technologies such as Windows Communication Foundation (WCF).

The two namespaces of most interest for networking are System.Net and System.Net.Sockets. The System.Net namespace is generally concerned with higher-level operations, such as downloading and uploading files, and making web requests using HTTP and other protocols, whereas System.Net.Sockets contains classes to perform lower-level operations. You will find these classes useful when you want to work directly with sockets or protocols, such as TCP/IP. The methods in these classes closely mimic the Windows socket (Winsock) API functions derived from the Berkeley sockets interface. You will also find that some of the objects that this chapter works with are found in the System.IO namespace.

Later chapters discuss how you can use C# to write powerful, efficient, and dynamic web pages using ASP.NET. For the most part, the clients accessing ASP.NET pages will be users running Internet Explorer or other web browsers such as Chrome, Opera, or Firefox. However, you might want to add web-browsing features to your own application, or you might need your applications to programmatically obtain information from a website. In this latter case, it is usually better for the site to implement a web service. However, when you are accessing public Internet sites, you might not have any control over how the site is implemented.

### THE WEBCLIENT CLASS

If you only want to request a file from a particular URI (uniform resource identifier), then you will find that the easiest .NET class to use is System.Net.WebClient. This is an extremely high-level class designed to perform basic operations with only one or two commands. The .NET Framework currently supports URLs beginning with the http:, https:, and file: identifiers.

> NOTE The term URL (uniform resource locator) is no longer in use in new technical specifications; URI (uniform resource identifier) is now preferred. URI has roughly the same meaning as URL, but it is a bit more general because URI does not imply you are using one of the familiar protocols, such as HTTP or FTP.

### Downloading Files

Two methods are available for downloading a file using WebClient. The method you choose depends on how you want to process the file's contents. If you simply want to save the file to disk, then you use the DownloadFile method. This method takes two parameters: the URI of the file and a location (path and filename) to save the requested data:

```
WebClient client = new WebClient();
client.DownloadFile("http://www.reuters.com/", "ReutersHomepage.htm");
```

More commonly, your application will want to process the data retrieved in response from the website. To do this, use the OpenRead method, which returns a Stream reference that you can then use to retrieve the data into memory:

```
WebClient client = new WebClient();
Stream strm = client.OpenRead("http://www.reuters.com/");
```

### Basic WebClient Example

The first example demonstrates the `WebClient.OpenRead` method. You will display the contents of the downloaded page in a `ListBox` control. To begin, create a new project as a standard C# Windows Forms application and add a `ListBox` called `listBox1` with the docking property set to `DockStyle.Fill`. At the beginning of the file, you need to add the `System.Net` and `System.IO` namespaces references to your list of using directives. You then make the following changes to the constructor of the main form:

```
public Form1()
{
    InitializeComponent();
    WebClient client = new WebClient();
    Stream strm = client.OpenRead("http://www.reuters.com");
    StreamReader sr = new StreamReader(strm);
    string line;

    while ((line = sr.ReadLine()) != null)
    {
        listBox1.Items.Add(line);
    }

    strm.Close();
}
```

In this example, you connect a `StreamReader` class from the `System.IO` namespace to the network stream. This allows you to obtain data from the stream as text through the use of higher-level methods, such as `ReadLine`. This is an excellent example of the point made in Chapter 24, “Manipulating Files and the Registry,” about the benefits of abstracting data movement into the concept of a stream. Figure 26-1 shows the results of running this sample code.

![](img/9fdff676649c44eb6299d9627f96c2c3_800_0.png)

The `WebClient` class also has an `OpenWrite` method. This method returns a writable stream for sending data to a URI. You can also specify the method used to send the data to the host; the default method is `POST`. The following code snippet assumes a writable directory named accept on the local machine. The code creates a file in the directory with the name `newfile.txt` and the contents `Hello World`:

```
WebClient webClient = new WebClient();
Stream stream = webClient.OpenWrite("http://localhost/accept/newfile.txt", "*");
StreamWriter streamWriter = new StreamWriter(stream);
streamWriter.WriteLine("Hello World!");
streamWriter.Close();
```

### Uploading Files

The `WebClient` class also features `UploadFile` and `UploadData` methods. You use these methods when you need to post an HTML form or upload an entire file. `UploadFile` uploads a file to a specified location given the local filename, whereas `UploadData` uploads binary data supplied as an array of bytes to the specified URI (there is also a `DownloadData` method for retrieving an array of bytes from a URI):

```
WebClient client = new WebClient();
client.UploadFile("http://www.ourwebsite.com/NewFile.htm",
    "C:\\WebSiteFiles\\NewFile.htm");
byte[] image;
// code to initialize image so it contains all the binary data for
// some jpg file
client.UploadData("http://www.ourwebsite.com/NewFile.jpg", image);
```

The `WebClient` class is very simple to use, but it has very limited features. In particular, you cannot use it to supply authentication credentials—a particular problem with uploading data is that not many sites accept uploaded files without authentication. It is possible to add header information to requests and to examine any headers in the response, but only in a very generic sense—there is no specific support for any one protocol. This behavior is fine if you want to write a web client class that deals with one protocol for sending a request and receiving a response, such as HTTP or FTP. It cannot handle any features specific to any one protocol, such as cookies, which are specific to HTTP. To take advantage of these features, you need to use a family of classes based on two other classes in the `System.Net` namespace: `WebRequest` and `WebResponse`.

### WEBREQUEST AND WEBRESPONSE CLASSES

The `WebRequest` class represents the request for information to send to a particular URI. The URI is passed as a parameter to the `Create` method. A `WebResponse` represents the data you retrieve from the server. By calling the `WebRequest.GetResponse` method, you actually send the request to the web server and create a `WebResponse` object to examine the return data. As with the `WebClient` object, you can obtain a stream to represent the data, but in this case you use the `WebResponse.GetResponseStream` method.

This section briefly discusses a few of the other areas supported by `WebRequest`, `WebResponse`, and other related classes. The first example downloads a web page using these classes, which is the same example as before but using `WebRequest` and `WebResponse`. In the process, you uncover the class hierarchy involved, and then see how to take advantage of extra HTTP features that are supported by this hierarchy.

The following code shows the modifications you need to make to the `BasicWebClient` sample to use the `WebRequest` and `WebResponse` classes:

```
public Form1()
{
    InitializeComponent();
}
