# 3.7 UNDERSTANDING THE HTTP PROTOCOL

HTTP, or Hypertext Transfer Protocol, is a protocol used for transferring hypertext requests and information between servers and browsers. HTTP is the foundation of data communication on the World Wide Web.

# Overview of HTTP

HTTP is a client-server protocol: requests are sent by one entity, the user-agent (or, more typically, a web browser), and responses are received from another, the origin server. HTTP is a stateless protocol, meaning each command is executed separately, without any knowledge of the commands that came before it.

HTTP uses a number of different methods, also known as verbs, to indicate the desired action to be performed on the identified resource. Some of the most commonly used HTTP methods include:

+   - GET: Requests a representation of the specified resource. Requests using GET should only retrieve data and should have no other effect.
+   - POST: Sends data to the server for a new resource. It often causes a change in state or side effects on the server.
+   - PUT: Replaces all the current representations of the target resource with the uploaded content.
+   - DELETE: Deletes the specified resource.

# HTTP Request

An HTTP request message is composed of the request line (which includes the method, URI, and HTTP version), request headers, an empty line, and an optional message body. Here's an example of an HTTP request to get an HTML page: