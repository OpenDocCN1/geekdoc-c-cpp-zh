The `WebClient` class also has an `OpenWrite` method. This method returns a writable stream for sending data to a URI. You can also specify the method used to send the data to the host; the default method is `POST`. The following code snippet assumes a writable directory named accept on the local machine. The code creates a file in the directory with the name `newfile.txt` and the contents `Hello World`:

```
WebClient webClient = new WebClient();
Stream stream = webClient.OpenWrite("http://localhost/accept/newfile.txt", "*");
StreamWriter streamWriter = new StreamWriter(stream);
streamWriter.WriteLine("Hello World!");
streamWriter.Close();
```

# Uploading Files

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

# WEBREQUEST AND WEBRESPONSE CLASSES

The `WebRequest` class represents the request for information to send to a particular URI. The URI is passed as a parameter to the `Create` method. A `WebResponse` represents the data you retrieve from the server. By calling the `WebRequest.GetResponse` method, you actually send the request to the web server and create a `WebResponse` object to examine the return data. As with the `WebClient` object, you can obtain a stream to represent the data, but in this case you use the `WebResponse.GetResponseStream` method.

This section briefly discusses a few of the other areas supported by `WebRequest`, `WebResponse`, and other related classes. The first example downloads a web page using these classes, which is the same example as before but using `WebRequest` and `WebResponse`. In the process, you uncover the class hierarchy involved, and then see how to take advantage of extra HTTP features that are supported by this hierarchy.

The following code shows the modifications you need to make to the `BasicWebClient` sample to use the `WebRequest` and `WebResponse` classes:

```
public Form1()
{
    InitializeComponent();
}
```