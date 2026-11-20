
```json
{
    "_args": [
        [
            "express@~4.13.1",
        ]
    ],
    "_from": "express@>=4.13.1 <4.14.0",
    "_id": "express@4.13.3",
    "_inCache": true,
    "_installable": true,
    "_location": "/express",
    "_npmUser": {
        "email": "doug@somethingdoug.com",
        "name": "dougwilson"
    }
```

## Summary

- A module in Node.js is a logical encapsulation of code in a single unit. Separation into modules makes code more manageable and maintainable for future purposes
- There are many modules available in the market which can be used within Node.js such as express, underscore, mongoDB, etc.
- The node package manager (npm) is used to download and install modules which can then be used in a Node.js application.
- One can create custom NPM modules, extend these modules and also publish these modules.
- The Node package manager has a complete set of commands to manage the npm modules on the local system such as the installation, un-installation, searching, etc.
- The package.json file is used to hold the entire metadata information for an npm module.

## Chapter 4: Create Server and Get Data

The Node.js framework is mostly used to create server based applications. The framework can easily be used to create web servers which can serve content to users.

There are a variety of modules such as the "http" and "request" module, which helps in processing server related requests in the web server space. We will have a look at how we can create a basic web server application using Node.js.

### Node.js as web server using HTTP

Let's look at an example of how to create and run our first Node.js application.

Our application is going to create a simple server module which will listen on port 7000. If a request is made through the browser on this port, then server application will send a 'Hello World' response to the client.

```
var http = require('http')
var server = http.createServer(function(request, response)
{
    response.writeHead(200,
    {"Content-Type" : "text/plain"});
    response.end("Hello World\n");
});
server.listen(7000);
```

### Code Explanation:

- 1. The basic functionality of the require function is that it reads a JavaScript file, executes the file, and then proceeds to return the exports object. So in our case, since we want to use the functionality of the http module, we use the require function to get the required functions from the http module so that it can be used in our application.
- 2. In this line of code, we are creating a server application which is based on a simple function. This function is called whenever a request is made to our server application.
- 3. When a request is received, we are saying to send a response with a header type of '200.' This number is the normal response which is sent in an http header when a successful response is sent to the client.
- 4. In the response itself, we are sending the string 'Hello World.'
- 5. We are then using the server.listen function to make our server application listen to client requests on port 7000. You can specify any available port over here.

If the command is executed successfully, the following Output will be shown when you run your code in the browser.

### Output:

![](img/cbcb6538723209554d9dc578069d9e55_37_0.png)

From the output,

- You can clearly see that if we browse to the URL of localhost on port 7000, you will see the string 'Hello World' displayed in the page.
- Because in our code we have mentioned specifically for the server to listen on port 7000, we are able to view the output when browsing to this url.

Here is the code for your reference

```
var http = require('http')
var server = http.createServer(function(request, response)
{
response.writeHead(200,
{"Content-Type" : "text/plain"});
response.end("Hello World\n");
});
server.listen(7000);
```

## Handling GET Requests in Node.js

Making a GET Request to get the data from another site is relatively very simple in Node.js. To make a Get request in Node.js, we need to first have the request module installed. This can be done by executing the following line in the command line

```
npm install request
```

The above command requests the Node package manager to download the required request modules and install them accordingly.

When your npm module has been installed successfully, the command line will show the installed module name and version: <name>@<version>.

![](img/cbcb6538723209554d9dc578069d9e55_38_0.png)

> The request module and its version number

In the above snapshot, you can see that the 'request' module along with the version number 2.67.0 was downloaded and installed.

Now let's see the code which can make use of this 'request' command.

```
var request = require("request");
request("http://www.google.com", function(error, response, body)
{
    console.log(body);
});
```

### Code Explanation:

- 1. We are using the 'require' module which was installed in the last step. This module has the necessary functions which can be used to make GET requests to websites.
- 2. We are making a GET Request to www.google.com and subsequently calling a function when a response is received. When a response is received the parameters(error, response, and body) will have the following values
    - a. Error – In case there is any error received when using the GET request, this will be recorded here.
    - b. Response- The response will have the http headers which are sent back in the response.
    - c. Body- The body will contain the entire content of the response sent by Google.
- 3. In this, we are just writing the content received in the body parameter to the console. So basically, whatever we get by going to **www.google.com** will be written to the console.

Here is the code for your reference

```
var request = require("request");
request("http://www.google.com", function(error, response, body)
{
console.log(body);
});
```

### Summary

- The Node.js framework can be used to develop web servers using the 'http' module. The application can be made to listen on a particular port and send a response to the client whenever a request is made to the application.
- The 'request' module can be used to get information from web sites. The information would contain the entire content of the web page requested from the relevant web site.

## Chapter 5: Node.js with Express

In this tutorial, we will also have a look at the express framework. This framework is built in such a way that it acts as a minimal and flexible Node.js web application framework, providing a robust set of features for building single and multipage, and hybrid web application.

### What is Express.js

Express.js is a Node.js web application server framework, which is specifically designed for building single-page, multi-page, and hybrid web applications.

It has become the standard server framework for Node.js. Express is the backend part of something known as the MEAN stack.

The MEAN is a free and open-source JavaScript software stack for building dynamic web sites and web applications which has the following components;

- 1) MongoDB - The standard NoSQL database
- 2) Express.js - The default web applications framework
- 3) Angular.js - The JavaScript MVC framework used for web applications
- 4) Node.js - Framework used for scalable server-side and networking applications.

The Express.js framework makes it very easy to develop an application which can be used to handle multiple types of requests like the GET, PUT, and POST and DELETE requests.

### Installing and using Express

Express gets installed via the Node Package Manager. This can be done by executing the following line in the command line

```
npm install express
```

The above command requests the Node package manager to download the required express modules and install them accordingly.

Let's use our newly installed Express framework and create a simple "Hello World" application.

Our application is going to create a simple server module which will listen on port 3000. In our example, if a request is made through the browser on this port, then server application will send a 'Hello World' response to the client.

```
var express = require('express');
var app = express();
app.get('/', function(req, res)
{
    res.send('Hello World!');
});
var server = app.listen(3000, function() {});
```

### Code Explanation:

- 1. In our first line of code, we are using the require function to include the "express module."
- 2. Before we can start using the express module, we need to make an object of the express module.
- 3. Here we are creating a callback function. This function will be called whenever anybody browses to the root of our web application which is http://localhost:3000. The callback function will be used to send the string Hello World to the web page.
- 4. In the callback function, we are sending the string "Hello World" back to the client. The 'res' parameter is used to send content back to the web page. This 'res' parameter is something that is provided by the 'request' module to enable one to send content back to the web page.
- 5. We are then using the listen function to make our server application listen to client requests on port 3000. You can specify any available port over here.
