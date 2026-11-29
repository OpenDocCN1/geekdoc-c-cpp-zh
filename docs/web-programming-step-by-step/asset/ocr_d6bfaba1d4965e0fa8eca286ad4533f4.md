Explorer 6 and below. As discussed previously IE6 implements a different object for doing Ajax requests, called Microsoft.XMLHTTP. Enter Prototype. The Prototype library offers a friendlier set of Ajax wrapper objects that help us to implement cross-browser Ajax functionality more easily. The most fundamental of these is the Ajax.Request object. (Yes, the name has a period in it; technically it's a nested object named Request inside one named Ajax.) Simply constructing an Ajax.Request object with the proper parameters will initiate an asynchronous Ajax request to any URL. You like and call any function you like when it is complete.

```
new Ajax.Request(
    "url",
    {
        option : value,
        option : value,
        ...
        option : value
    }
);
```

# Example 12.11 Syntax template for Prototype's Ajax.Request object

The syntax for using Ajax.Request is shown in Example 12.11. The syntax is a bit odd and deserves some discussion. First, the overall statement is just constructing an object of type Ajax.Request. The object is not being stored into any variable; its constructor does all the work we need. The constructor accepts two parameters: the URL to be fetched as a string, and a group of options within braces. The options are written as an option name followed by a colon and the option's value, and are separated by commas. Technically this syntax of option/value pairs between braces is a declaration of an anonymous object, which is being passed as a parameter to the Ajax.Request. This is a common idiom used by JavaScript libraries to allow the passing of a large number of optional parameters.

**anonymous object**
One that is declared but not given a name or stored into a variable.

There are quite a few options that can be passed to the Ajax.Request. Table 12.3 provides a partial list of the most useful ones. The most common option we'll set will be method, but later in this chapter we'll also use the parameters option to make a request that uses query parameters.

| Option Name | Description |
| :--- | :--- |
| method | how to fetch the request from the server; either "get" or "post" (default "post") |
| parameters | query string parameters to pass to the server, if any, as a string or object |
| asynchronous | whether the request should be sent asynchronously (default true) |

# Table 12.3 Ajax.Request options

For this example the first option we'll pass is method, which we'll set to "get" instead of the default "post". As discussed previously in the chapter on HTML forms, an HTTP GET request is generally one that just fetches a file or retrieves information, while a POST request is one that often submits information back to a web server to be saved or processed. At the moment all we are doing is downloading plain text files so a GET request is the appropriate for now.