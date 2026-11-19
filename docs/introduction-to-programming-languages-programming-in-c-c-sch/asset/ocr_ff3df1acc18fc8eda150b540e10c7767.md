![](bbox=[0.206, 0.092, 0.768, 0.313])

# Figure 6.6. Enter the parameter value from a web browser.

The above process is in fact in the test mode. It is possible only when the services are launched on a local host. In this mode, the services cannot be remotely accessed by other application builders over the Internet. They must be deployed on an Internet-accessible server and be given a URL in order for them to be accessed by other WS or applications on the Internet. If you want to make the services available on the Internet, you have two different ways to do it.

First, you can publish the services on your Windows XP computer by following these steps. In your Visual Studio WS project, you can choose menu item “Build”–“Publish Web Site.” Then a dialog window will be open. You can choose a location in your computer to host the services; for example, you can choose the location: C:\Inetpub\wwwroot\WebStrarServices, where Inetpub\wwwroot is the web directory managed by the Internet Information Server (IIS), which is an optional component of the Windows XP operating system. You need to install IIS in order to run WS from your Window XP machine. Once the website is published, a web page with the address http://localhost/WebStrarServices/Service.asmx will open, which will display the same services shown in Figure 6.5. Replacing the word “localhost” with the IP address of the local machine, we obtain the URL of the WS (i.e., http://149.169.177.107/WebStrarServices/ Service.asmx will be the URL of the services).

Second, you can publish the services if you have access to a web server (e.g., a machine running Windows Server and IIS). The service discussed here has been deployed on the server at the following address:

http://venus.eas.asu.edu/WSRepository/Services/BasicThree/Service.asmx

Once the services are deployed on a server, the WS can be accessed only through their programming interfaces. The following code shows an example of writing a SOAP/HTTP request to call the WS abs, and the response from the WS to be sent back to the service requester.

The following code shows the SOAP request, where the length needs to be replaced with the actual value.

```
POST /WebStrar/Service1.asmx HTTP/1.1
Host: localhost
Content-Type: text/xml; charset=utf-8
Content-Length: length
SOAPAction: "http://tempuri.org/abs"
<?xml version="1.0" encoding="utf-8"?>
```