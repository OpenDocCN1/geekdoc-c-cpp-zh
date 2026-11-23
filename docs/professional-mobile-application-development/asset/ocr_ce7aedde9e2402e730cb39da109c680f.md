# Web Sockets

The HTTP protocol is designed for servers to respond to client requests. The client asks for a resource and the server delivers that resource. A problem arises if the server wants to deliver a resource to the client. For example, a stock viewing site like http://www.google.com/finance?q=p would be more valuable if it were able to update data on the client when the stock data changes. Today the most supported way to do this is by having the client continually ask the server “Do you have any new data for me?” This is wasteful because oftentimes the answer is no. That method is known as polling. Using Web Sockets a web server is able to deliver new data to the client without the client having to ask for the new information.

As of this writing Web Sockets are an emerging technology that not all browsers support. As support becomes more mainstream, web applications for things like e-mail, weather, traffic information, and so on will benefit from the ability for servers to notify clients when there is more current information.

# Web Service Callbacks

Sometimes a web service needs to call another one after it is finished. For example, if a web service is exposed that delivers faxes, the fax will take a long time to send. When submitting the fax request, the calling service should make the request and then disconnect instead of waiting for the result. However, the calling service eventually needs to know the result of the fax. To enable this web service, callbacks are used. Consider the following POST request:

```
POST http://faxservice.com/fax/000123456 HTTP/1.1
Host: faxservice.com
content-type: application/json
Content-Length: 107

{
"faxId": "9839384",
"OnComplete": "http://www.gravityworksdesign.com/faxresultreceiver",
"MessageBody": "sending a fax"
}
```

The requester submits that HTTP POST request to inform the fax service to make a fax to 000123456. After the fax service executes that request and gets a result, it calls the OnComplete service at http://www.EXAMPLE.com/faxresultreceiver passing the result and the faxID. This enables the original requester to match that faxId and result with the request it initiated.

# SUMMARY

This chapter covered a lot of ground. Initially the chapter discussed overall web service concepts before diving into specific implementations of example services on a variety of technologies. The first walkthrough created an OData web service on the Linux platform. The next set of walkthroughs focused on three Microsoft technologies on the Windows platform: WCF, OData, and ASP.NET MVC.