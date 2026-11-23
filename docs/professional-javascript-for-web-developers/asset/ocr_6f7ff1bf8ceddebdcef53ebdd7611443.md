+   > Cookies are neither sent with requests nor received with responses.
+   > There is no access to set request headers other than Content-Type.
+   > There is no access to response headers.
+   > Only GET and POST requests are supported.

These changes mitigate issues related to _cross-site request forgery_ (CSRF) and cross-site scripting (XSS) attacks. The resource being requested can dynamically decide whether to set the `Access-Control-Allow-Origin` header based on any data it deems appropriate: user-agent, referrer, and so on. As part of the request, an `Origin` header is sent with a value indicating the origin domain of the request, allowing the remote resource to recognize an XDR request explicitly.

XDR object usage looks very similar to XHR object use. You create a new instance of `XDomainRequest`, call the `open()` method, and then call the `send()` method. Unlike the `open()` method on XHR objects, the one on XDR objects accepts only two arguments: the request type and the URL.

All XDR requests are executed asynchronously, and there is no way to create a synchronous request. When a request is returned, a `load` event fires and the `responseText` property is filled with the response, as follows:

![](bbox=[0.1, 0.455, 0.15, 0.525])

```
var xhr = new XDomainRequest();
xhr.onload = function() {
    alert(xhr.responseText);
};
xhr.open("get", "http://www.somewhere-else.com/page/");
xhr.send(null);
```

When the response is received, you have access to only the raw text of the response; there is no way to determine the status code of the response. The `load` event is fired for all valid responses and an `error` event is fired for all failures, including the lack of an `Access-Control-Allow-Origin` header on the response. Unfortunately, you receive no additional information about the error that occurred, so just knowing that the request was unsuccessful must be enough. To detect an error, assign an `onerror` event handler, as shown in this example:

```
var xhr = new XDomainRequest();
xdr.onload = function() {
    alert(xhr.responseText);
};
xdr.onerror = function() {
    alert("An error occurred.");
};
xdr.open("get", "http://www.somewhere-else.com/page/");
xdr.send(null);
```