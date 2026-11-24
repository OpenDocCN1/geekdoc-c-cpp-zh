script rather than the hard-coded browser's machinery. As a developer, you make yourself responsible for deciding how to run the request and how to process the returned markup. On the server side, however, any URL you invoke always returns plain HTML markup.

The other pattern is Browser-Side Templating (BST) and is based on the idea that the browser places script-led requests for raw data to be incorporated in the user interface by some script-based presentation logic.

In this chapter, I'll dig out these two patterns and explore technologies related to ASP.NET Web Forms that make it work.

# The Ajax Infrastructure

Typically, Web applications work by submitting user-filled forms to the Web server and displaying the markup returned by the Web server. The client-to-server communication employs the HTTP protocol and is usually conducted by the browser. The new model heralded by Ajax is based on an alternate engine that can be driven by some script code embedded in the page.

There are many benefits to writing Ajax applications. First and foremost, the page that triggers the call remains up and running and refreshes its Document Object Model (DOM) with the freshly downloaded data. No page replacement occurs, and the overall user experience is smooth and continual. In addition, you can fire and control asynchronously and potentially lengthy operations without freezing the current UI. An Ajax application minimizes user frustration, provides timely feedback about what's going on, and can deliver great mashed-up content.

# The Hidden Engine of Ajax

Let's find out more about the internal HTTP engine that makes it possible to create and execute script-led HTTP requests. The key to the success of Ajax is that at some point around 2005, perhaps because of a rare astral conjunction, nearly all browsers on the marketplace happened to support the same component with a common API—the XMLHttpRequest object. This is the real hidden engine of Ajax applications, whatever browser you pick up and whatever the underlying platform might be.

# The Classic Browser-Led Model

Using the local Domain Name System (DNS) resolver in the operating system, the browser resolves the requested URL to an IP address and opens a socket. An HTTP packet travels over the wire to the given destination. The packet includes the form and all its fields. The request is captured by the Web server and typically forwarded to an internal module for further