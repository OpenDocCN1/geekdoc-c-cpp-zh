```
console.log('Server running at http://localhost:${ port }');
```

Run it with node webhello.js and you'll see Server running at http://localhost:3000/ or similar. Open that address in your web browser to view a web page with a “Hello World!” paragraph.

![](bbox=[0.12, 0.21, 0.84, 0.67])

The code does the following:

+   • It defines a variable for the server’s port. This can be passed on the command line, a PORT environment variable, or it falls back to 3000.

+   • It uses the HTTP createServer library to create a web server which listens on that port. When its callback function receives a request, it can examine the details in the req object and return a response using the res object.

This is a simple example, and the server returns the same “Hello World!”