Synchronous processing : When a user request's for a page he has to wait until the complete round trip happens. In short the request / response work on a synchronous model rather than asynchronous which makes user experience very difficult. How many times it has happened that you are requesting a page and you see the below screen...frustrating right.

![](bbox=[0.15, 0.16, 0.85, 0.22])

Unnecessary processing by server : Because we are posting unnecessary information to the server, the server is overloaded with unnecessary processing.

# (B) What is Ajax?

Ajax is a set of client side technologies that provides asynchronous communication between user interfaces and web server. So the advantages of using Ajax are asynchronous communication, minimal data transfer and server is not overloaded with unnecessary load.

# (B) What is the basic fundamental behind Ajax?

XmlHttpRequest is the basic fundamental behind Ajax. This allows the browser to communicate to a back end server asynchronously.XmlHttpRequest object allows the browser to communicate with server with out making post backs.

# (B) What is JSON?

JSON is a very lightweight data format based on a subset of the JavaScript syntax, namely array and object literals. JSON allows communicating with server in a standard way. JSON is used as communication notation instead of XML.

```
var oBike = {
    "color" : "Green",
    "Speed" : 200,
};
alert(oBike.color); //outputs "Green"
alert(oBike.Speed); //outputs 200
```

The above code creates an object bike with two properties Color and Speed.

# (B) How do we use XMLHttpRequest object in JavaScript?

Below is a code snippet which shows how to use XMLHttpRequest object. In this code snippet we are sending a GET request on the local IIS. Below is the explanation of the code snippet according to the numbers specified in the code snippet.

1,2,3,4 - This is like checking which is this browser and create the objects accordingly. XMLHttpRequest objects have different ways of technical implementation according to different browsers. In Internet explorer it's an activtex object but in other browsers its XMLHttpRequest. So if windows.XMLHttpRequest does not return null then we can create XMLHttpRequest object. If it