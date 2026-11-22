printer or disk drives. This limitation alone prevents such programs from doing much of the most useful work of the Internet, such as database connectivity and user tracking.

The server is also a computer; it's possible to write programs designed to operate on the server rather than the client. This arrangement has a number of advantages:

+   - Server-side programs run on powerful web server computers.
+   - The server can freely work with files and databases.
+   - The code returned to the user is plain XHTML, which can be displayed on any web browser.

# Installing PHP and Apache

PHP is only interesting when it runs on a computer configured as a web server. One way or another, you need access to a computer with at least three components on it: The PHP interpreter, a web server (such as Apache or Microsoft IIS), and some sort of database management system (usually MySQL).

# Using an Existing Server

For most people, there's no need to run your own active web server from home. There are many free and inexpensive web hosts available that provide PHP hosting. There are a number of reasons to take advantage of these services:

+   - Installing a server can be a pain. As you'll see in this chapter, there's a lot to putting together a web server, and it's good to let somebody else do the work if you can.
+   - Most broadband agreements forbid servers. If you're using a standard home-based broadband service (DSL or cable), you probably agreed not to run a web server as part of the contract. (Often the upload speeds are slowed on these connections to discourage running a server.)
+   - A server requires a permanent address. When a computer is attached to the Internet, it is given a special number called an IP address. Home-based connections often change this address, which is fine if you're a web client, but unacceptable for server applications.
+   - Running a server opens some security risks. It's not terribly dangerous to run a web server, but you are adding vulnerability. As a beginner, you may not want to worry about that risk yet.
+   - Running a web server is a 24/7 commitment. People will become dependent on your server always being available. You can't just turn it off when you want to play a game or something. You probably shouldn't run a working web server on a machine that does other things, too.