AJAX was the answer to both of the problems indicated previously. AJAX, which you may also see written as just “Ajax,” refers to JavaScript’s capability to use a built-in object, XMLHttpRequest, to communicate with a web server without submitting a form or loading a page. This object is supported by Internet Explorer, Firefox, Chrome, and all other modern browsers.

Although the term AJAX was coined in 2005, the XMLHttpRequest object has been supported by browsers for years—it was developed by Microsoft and first appeared in Internet Explorer 5 (if you’re keeping track at home, that’s really old). In the past decade, it has become one of the cornerstones of advanced web application development. Another name for this technique is remote scripting.

> NOTE The term AJAX first appeared in an online article by Jesse James Garrett of Adaptive Path on February 18, 2005. It still appears here, which is well worth a read: http://adaptivepath.org/ideas/ajax-new-approach-web-applications/.

In the next few sections, we’ll look at the individual components of AJAX in a little more detail.

# The JavaScript Client (Front End)

Traditionally, JavaScript had one way of communicating with a server: through an HTML form submission. Remote scripting allows for much more versatile communication with the server. The A in AJAX stands for asynchronous, which means that the browser (and the user) isn’t left hanging while waiting for the server to respond. Here’s how a typical AJAX request works:

+   1. The script creates an XMLHttpRequest object and sends it to the web server. After sending the request, the script can continue performing other tasks.
+   2. The server responds by sending the contents of a file, or the output of a server-side program.
+   3. When the response arrives from the server, a JavaScript function is triggered to act on the data.
+   4. Because the goal is a more responsive user interface, the script usually displays the data from the server using the DOM, eliminating the need for a page refresh.

In practice, this happens very quickly—almost imperceptible to the user—but even with a slow server, it will still work. Also, because the requests are asynchronous, more than one request can be in progress at a time.

# The Server-Side Script (Back End)

The part of an application that resides on the web server is commonly referred to as the back end. You’ve learned about this concept in this book already, in your brief introduction to PHP in Chapter 5, “Introducing PHP.” The simplest back-end script is a static file on the server—JavaScript can request the file with XMLHttpRequest and then read and act on its contents.