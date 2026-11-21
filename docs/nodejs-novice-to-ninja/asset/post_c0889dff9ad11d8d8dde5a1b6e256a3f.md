
![](img/d4731c5479f6bfd1ada49d65047b9e4c_31_0.png)

Experiment with different URL paths and analyze the nameArg declaration to understand how it works.

Switch back to the Node.js terminal after you've tried a few URLs. It's logging each request, and you'll see something like this:

```
$ node webhello.js
Server running at http://localhost:3000/
/from/Node.js
/favicon.ico
/craig
/favicon.ico
```

What are those unexpected /favicon.ico requests? You'll investigate further and debug in the next chapter.

## Restarting Node.js Applications with Nodemon

You must restart a running Node.js application every time you make a change. Pressing ctrl | Cmd + c and launching again will quickly become tiresome.

[Nodemon](https://nodemon.io/) is a utility that monitors your source files for changes and automatically restarts the application. Install it globally with npm:

```
npm install -g nodemon
```

You can now use nodemon in place of node to launch any Node.js application. For example:

```
nodemon webhello.js
```

(You can pass any arguments as before.)

When you save a code change, Nodemon restarts the application and you'll see a log entry in the terminal:

```
[nodemon] restarting due to changes...
[nodemon] starting `node webhello.js`
```

If it doesn't work, try running nodemon with the --legacy-watch / -L argument:

```
nodemon -L webhello.js
```

Refer to the [Nodemon documentation](https://github.com/remy/nodemon) for more options.

## Executing Scripts from Windows Powershell

By default, Windows Powershell won't let you execute third-party scripts such as nodemon. Enter this command in a Powershell window to permit script execution:

```
Set-ExecutionPolicy RemoteSigned -Scope CurrentUser
```

You can find a video demonstration of the web application in action here.

## Web Application Considerations

### Complexity Ahead

This section covers some advanced topics. Don't worry if it doesn't make sense now. We'll revisit the information later.

It's astonishing that this lightweight script implements a functional web server. The app is permanently on, and it can retain its own state regardless of the number of users. For example, it could establish a database connection once at start-up, then reuse that same connection on every request.
Apache/PHP environments are usually stateless, so every page request must load configuration parameters and connect to a database before running a query.

However, Node.js applications run on a single processing thread:

- If your app fails, it fails for everyone and won't restart unless you have appropriate monitoring in place. Options including PM2 and forever can help.
- If a single user triggers a long-running JavaScript function that takes ten seconds to complete, every user accessing at that time will be waiting at least ten seconds for a response. Asynchronous code solves the problem, but it takes time to understand the concepts.
- Scaling an application can be difficult. Throwing more RAM or CPUs onto an Apache/PHP server will improve response times. Node.js still runs on a single CPU core even when that CPU has 15 more at its disposal. Solutions such as clustering, PM2, and Docker containers can help by launching multiple instances of the same application.

In addition, Node.js web servers are not efficient at serving static files such as images, stylesheets, and client-side JavaScript. Production sites often use a front-end NGINX web server to serve static files or direct the request to the Node.js application when appropriate. This is known as a reverse proxy and it has benefits, such as:

- Static assets are served without any Node.js interaction. This avoids unnecessary processing and improves performance.
- Settings such as HTTPS certificates can be handled by NGINX rather than Node.js. This is especially practical when you have more than one instance of the same Node.js application running.
- A Node.js app can run on a port above 1000, so it doesn’t need elevated superuser permissions.

## Write Stateless Applications

Suppose your single Node.js app kept count of the number of logged-in users in a single global variable named userCount.

What would happen if you wanted to improve performance by launching two or more instances of the same app—perhaps on other servers? Any instance could handle a user login. The userCount value would be different—and wrong—on each running instance of the app.

During development, you’ll often work on a single running instance. However, I recommend you make it stateless to ensure it can scale and be more resilient. Always presume:

- multiple instances could be running anywhere, possibly on different ports or servers
- an instance can be started or stopped at any time
- a frontend web server will direct a single user’s request to any instance —regardless of which instance handled a previous request

In essence, avoid storing application or user state in variables or local files that could differ across instances. Use a database to retain state so every instance of the application can be synchronized.

## Summary

In this chapter, you’ve learned how to write simple console and web server applications using Node.js libraries alone. You’ve also seen how nodemon can automatically restart your app after updating code.

In the next chapter, you'll discover options for debugging and fixing problems in your Node.js code.

## Quiz

1. Which of the following statements is true:

- a. Node.js can only run web apps.
- b. Node.js web apps require web server software such as NGINX to run.
- c. Node.js web apps don't require web server software, but NGINX or similar can be beneficial on production sites.
- d. Node.js isn't suitable for running production web applications.

2. Which steps are necessary after modifying a Node.js app?

- a. Use a tool such as nodemon to monitor for changes and restart the application.
- b. If it's already running, stop the application with ctrl | Cmd + c and restart it.
- c. Close the terminal, open a new one, and start the application again.
- d. Any of the above.

3. Which Node.js object property returns command line arguments?

- a. process.arg
- b. process.argv
- c. process.argument
- d. process.env

4. Which Node.js object property returns environment variables?

- a. process.env
- b. process.envv
- c. process.environment
- d. process.arg

5. Can you launch multiple instances of the same Node.js app to improve resilience and performance?

- No. Only a single instance of a Node.js app can be launched at a time.
- Yes, but each instance must be on a separate real or virtual server.
- Yes, but containerization software such as Docker is essential.
- Yes, but the application should be stateless and receive requests via a load balancer or web server.

## Chapter 4: How to Debug Node.js Scripts

Tutorials often describe debugging in the final chapters. This can be frustrating if you encounter a problem at the start of your coding journey—which you will. Software development is complex.

If you’re lucky, your code will crash with an obvious error message. If you’re unlucky, your application will carry on regardless but not generate the results you expect. If you’re really unlucky, everything will work fine until the first user to arrive discovers a catastrophic, disk-wiping bug.

**Skip Ahead?**

This is a long chapter that describes several debugging options. You can skip ahead to the “Exercise: Debugging webhello.js” section (near the end of the chapter) if you’d like to get going. That said, a little learning now could save hours of effort later!

### What is Debugging?

**Debugging** is the black art of fixing software defects. Fixing a bug is often easy; a corrected character or additional line of code solves the problem. *Finding* that bug is another matter, and developers can spend many frustrating hours locating the source of an issue. Fortunately, Node.js has some great tools to help trace problems.

### How to Avoid Bugs

You can often prevent bugs before you test your application. Let’s look at some ways.
