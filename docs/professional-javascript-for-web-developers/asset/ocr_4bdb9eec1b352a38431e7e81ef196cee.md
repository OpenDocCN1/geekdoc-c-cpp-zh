```
function createXHR(){
 if (typeof XMLHttpRequest != "undefined"){
 return new XMLHttpRequest();
 } else if (typeof ActiveXObject != "undefined"){
 if (typeof arguments.callee.activeXString == "string"){
 var versions = ["MSXML2.XMLHttp.6.0", "MSXML2.XMLHttp.3.0",
 "MSXML2.XMLHttp"],

 i, len;

 for (i=0,len=versions.length; i < len; i++){
 try{
 new ActiveXObject(versions[i]);
 arguments.callee.activeXString = versions[i];
 break;
 }
 catch (ex){
 //skip
 }
 }
 }

 return new ActiveXObject(arguments.callee.activeXString);
 } else {
 throw new Error("No XHR object available.");
 }
}
```

The new code in this function first checks for the native XHR object and, if found, returns a new instance. If the native object isn't found, then it checks for ActiveX support. An error is thrown if neither option is available. You can then create an XHR object using the following code in all browsers:

```
var xhr = createXHR();
```

Since the XHR implementation in each browser is compatible with the original Internet Explorer version, you can use the created xhr object the same way in all browsers.

# XHR Usage

To begin using an XHR object, you will first call the method open(), which accepts three arguments: the type of request to be sent ("get", "post", and so on), the URL for the request, and a Boolean value indicating if the request should be sent asynchronously. Here's an example:

```
xhr.open("get", "example.php", false);
```

This line opens a synchronous GET request for example.php. There are a couple of things to note about this code. First, the URL is relative to the page on which the code is called, although an absolute path can be given as well. Second, the call to open() does not actually send the request; it simply prepares a request to be sent.