past! Browsers often behave differently when they encounter fake certificates. For example, they disable caching, which can lead to strange bugs on live servers.

I recommend you do either of the following:

+   - Use HTTP during development but be wary when referring to internal URLs that could be HTTPS on production servers.
+   - Generate a real, locally trusted SSL certificate using mkcert. These can be used on your own development PC, although you can’t share them with other team members (so they’ll need to generate their own certificates).

# Process Management

Node.js applications run on a single processing thread. In other words, 63 cores in your 64-core server CPU are sitting idle.

You can implement your own clustering code to run an application on all available CPU cores, but this can be difficult (see Chapter 12, as well as the Node.js documentation). A better solution is to use a process manager, which makes your live application more efficient by:

+   - running multiple instances across different CPU cores
+   - restarting an instance if (when) it crashes

For this to work, your application must be stateless. Avoid storing application or user state in variables or local files that could differ across instances.

![](bbox=[0.11, 0.75, 0.34, 0.9])