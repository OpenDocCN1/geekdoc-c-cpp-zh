# Handling GET Requests in Node.js

Making a GET Request to get the data from another site is relatively very simple in Node.js. To make a Get request in the node, we need to first have the request module installed. This can be done by executing the following line in the command line

```
npm install request
```

The above command requests the Node package manager to download the required request modules and install them accordingly.

When your npm module has been installed successfully, the command line will show the installed module name and version: <name>@<version>.

![](bbox=[0.0, 0.4, 1.0, 0.79])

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