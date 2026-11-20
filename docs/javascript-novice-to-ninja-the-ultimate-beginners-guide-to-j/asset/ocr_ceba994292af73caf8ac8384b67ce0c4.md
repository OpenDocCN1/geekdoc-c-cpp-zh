# Creating Response Objects

Although most of the time you will be dealing with a response object that is returned from a request you make, you can also create your own response objects using a constructor function:

```
const response = new Response( 'Hello!', {
  ok: true,
  status: 200,
  statusText: 'OK',
  type: 'cors',
  url: '/api'
});
```

The first argument is the data that is to be returned (for example a text stream, file or JSON data). The second argument is an object that can be used to provide values for any of the properties listed above.

These can be useful to use if you are creating an API that needs to send a response, or if you need to send a dummy response for testing purposes.

# Request Interface

We can get more fine-grained control over the request being made by providing a Request object as an argument. This allows a number of options to be set about the request.

Request objects are created using the Request() constructor, and include the following properties:

+   - url – The URL of the requested resource (the only property that is required).
+   - method – A string that specifies which HTTP method should be used for the request. By default, this is GET.
+   - headers – This is a Headers object (see later section) that provides details of the request’s headers.
+   - mode – Allows you to specify if CORS is used or not. CORS is enabled by default.