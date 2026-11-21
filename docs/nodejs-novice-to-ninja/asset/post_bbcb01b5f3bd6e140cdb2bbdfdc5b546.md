
## Chapter 3: Your First Node.js Application

In this chapter, you'll write, run, and debug your first Node.js programs. To keep it simple, these won't use any third-party modules or npm. They're self-contained scripts that use the standard library provided in Node.js.

### Your First Console App

Command-line console applications can be useful for automating tasks, formatting data, manipulating files, or any other laborious job that's best handled by a computer.

Create a directory for your project, such as console:

```
mkdir console
cd console
```

Then add a file named hello.js with the following content:

```
#!/usr/bin/env node
// output message
console.log('Hello World!');
```

Save and run it from the command line:

```
node hello.js
```

You should now see Hello World!.

![](img/d4731c5479f6bfd1ada49d65047b9e4c_22_0.png)

### What?

The first line in hello.js—#!/usr/bin/env node—is known as a **shebang** or **hashbang**. It's entirely optional and ignored when you run node hello.js, because you're passing the script to the Node.js runtime which executes the code.

However, the shebang can be useful in Linux and macOS because it specifies which runtime to use—in this case, node. You can run the script using ./hello.js alone but, before you can do that, you must permit direct execution by entering the following OS command in your terminal:

```
chmod +x ./hello.js
```

From then on you can run the script from the command line using this:

```
./hello.js
```

The OS analyses the shebang and runs the code using Node.js. It's not necessary to enter the full node hello.js command, although that will continue to work.

This is beyond the scope of Node.js and we won't use it again, because npm provides some cross-platform options. It's there should you need it.

To make the script more useful, you could pass a name on the command line.

The process.argv property in the standard library returns an array containing the command-line arguments:

- the first (element 0) is the node command itself
- the second (element 1) is the script you're running (hello.js)
- the third (element 2) is the first argument passed

Edit your hello.js script to extract the second argument and output it in the console.log() statement:

```
#!/usr/bin/env node
// fetch name from command or fallback
const nameArg = (process.argv[2] || 'world');
// output message
console.log(`Hello ${ nameArg }!`);
```

Save this, then run node hello.js Craig to see Hello Craig!.

![](img/d4731c5479f6bfd1ada49d65047b9e4c_23_0.png)

If you omit the parameter (node hello.js), the app falls back to Hello world.

![](img/d4731c5479f6bfd1ada49d65047b9e4c_24_0.png)

The fallback text of “world” is a little boring, so you could fetch the user’s name stored in the OS’s environment variables. The process.env property returns an object containing environment variable name/value pairs. Try entering process.env in the REPL. (See the section “Run JavaScript Commands in the Node.js REPL” in Chapter 2 for more on this.)

Linux and macOS devices define a USER variable, while Windows sets USERNAME. Ensure your script is cross-platform by examining both when declaring nameArg:

```
// fetch name from command argument, environment, or fallback
const nameArg = capitalize(process.argv[2] || process.env.USER ||
process.env.USERNAME ||
'world');

// output message
console.log(`Hello ${ nameArg }!`);

// capitalize the first letter of all words
function capitalize(str) {
  return str
    .trim()
    .toLowerCase()
    .split(' ')
    .map(word => word.charAt(0).toUpperCase() + word.slice(1))
    .join(' ');
}
```

Run the script with this:

```
node hello.js "from my node.js script"
```

You'll now see Hello From My Node.js Script!.

![](img/d4731c5479f6bfd1ada49d65047b9e4c_25_0.png)

You can see a video demonstration of this in action here.

### Your First Web Server App

Web applications require a web server to return HTML web pages when they're requested by a browser. The browser may then request other assets such as CSS stylesheets, client-side JavaScript, images, and Ajax-powered APIs.

Dedicated web servers such as Apache and NGINX are often used for this task. If Apache receives a request for a PHP file, it passes the content to the PHP interpreter, which runs the code. Apache receives the resulting output and returns it to the user’s browser. PHP developers often access Apache server variables or tweak permissions to enhance their code.

![](img/d4731c5479f6bfd1ada49d65047b9e4c_26_0.png)

Node.js takes a different approach: your JavaScript application is a web server. This sounds as though it’s complex to code, but the HTTP and HTTPS standard libraries do much of the work for you.

![](img/d4731c5479f6bfd1ada49d65047b9e4c_27_0.png)

Create a directory for your project, such as server:

```
mkdir server
cd server
```

Then add a file named webhello.js with the following content:

```
#!/usr/bin/env node

const
port = (process.argv[2] || process.env.PORT || 3000),
http = require('http');

http.createServer((req, res) => {
	console.log(req.url);

	res.statusCode = 200;
	res.setHeader('Content-Type', 'text/html');
	res.end('<p>Hello World!</p>');
}).listen(port);
console.log('Server running at http://localhost:${ port }');
```

Run it with node webhello.js and you'll see Server running at http://localhost:3000/ or similar. Open that address in your web browser to view a web page with a “Hello World!” paragraph.

![](img/d4731c5479f6bfd1ada49d65047b9e4c_28_0.png)

The code does the following:

- It defines a variable for the server’s port. This can be passed on the command line, a PORT environment variable, or it falls back to 3000.
- It uses the HTTP createServer library to create a web server which listens on that port. When its callback function receives a request, it can examine the details in the req object and return a response using the res object.

This is a simple example, and the server returns the same “Hello World!” response regardless of the URL. Try accessing http://localhost:3000/, http://localhost:3000/abc/, or http://localhost:3000/abc/123/: every page is the same.

### Port 3000?

Web servers listen for HTTP requests on port 80 and HTTPS requests on port 443. You can set a different port, but you must specify it on the URL.

Using the standard ports has drawbacks:

- They may be in use by other software, such as other web servers or Skype.
- Linux and macOS block apps listening on ports below 1000 unless they're launched by a superuser. This grants your script unlimited rights, where it could do anything such as wiping your OS or posting passwords to Twitter. Remember, you're running your code as well as hidden code inside Node.js and any modules you've installed.

It's safer to run web applications with standard permissions on a higher port. Live production servers can use a web server such as NGINX to forward requests to Node.js.

Let's improve the application by saying “hello” to a string passed on the URL. The URL is available in req.url, so you can strip any non-word characters and capitalize as before. Update the script to this:

```
#!/usr/bin/env node

const
port = (process.argv[2] || process.env.PORT || 3000),
http = require('http');

http.createServer((req, res) => {
console.log(req.url);
const nameArg = capitalize( req.url.replace(/[\^\w.,-]/g, ' ')
.replace(/\s+/g, ' ').trim() || 'world' );
res.statusCode = 200;
res.setHeader('Content-Type', 'text/html');
res.end(`<p>Hello ${ nameArg }!</p>`);
}).listen(port);

console.log(`Server running at http://localhost:${ port }/`);

// capitalize the first letter of all words
function capitalize(str) {
    return str
    .trim()
    .toLowerCase()
    .split(' ')
    .map(word => word.charAt(0).toUpperCase() + word.slice(1))
    .join(' ');
}
```

Now open http://localhost:3000/from/Node.js in your browser. Chances are that you'll see “Hello World!”, because your previous application instance is still running!

Switch to the terminal and press Ctrl | Cmd + C to stop the application. Restart it with node webhello.js, return to your browser, and refresh the page to see “Hello From Node.js!”
