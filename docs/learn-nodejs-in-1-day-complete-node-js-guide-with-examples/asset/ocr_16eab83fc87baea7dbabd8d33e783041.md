# # Node as web server using HTTP

Let's look at an example of how to create and run our first Node js application.

Our application is going to create a simple server module which will listen on port no 7000. If a request is made through the browser on this port no, then server application will send a 'Hello World' response to the client.

```
var http=require('http')
var server=http.createServer((function(request, response)
{
    response.writeHead(200,
    {"Content-Type" : "text/plain"});
    response.end("Hello World\n");
}));
server.listen(7000);
```

# ## Code Explanation:

+   1. The basic functionality of the require function is that it reads a javascript file, executes the file, and then proceeds to return the exports object. So in our case, since we want to use the functionality of the http module, we use the require function to get the required functions from the http module so that it can be used in our application.
+   
+   2. In this line of code, we are creating a server application which is based on a simple function. This function is called whenever a request is made to our server application.
+   
+   3. When a request is received, we are saying to send a response with a header type of '200.' This number is the normal response which is sent in an http header when a successful response is sent to the client.
+   
+   4. In the response itself, we are sending the string 'Hello World.'
+   
+   5. We are then using the server.listen function to make our server application listen to client requests on port no 7000. You can specify any available port over here.

If the command is executed successfully, the following Output will be shown when you run your code in the browser.

# ## Output: