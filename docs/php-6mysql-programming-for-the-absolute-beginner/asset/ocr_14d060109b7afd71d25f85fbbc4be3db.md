+   • Professional web hosting is a bargain (often free). Do a search for free PHP hosting and you'll find dozens of sites offering free PHP and MySQL hosting. Some of these services don't even embed advertisements. You can upgrade to a commercial site for a very low price (often less than $10/month) for more features. Hosting services are a bargain.

+   • You'll eventually want a domain name. You'll probably want some sort of domain name for your service (so people can type it in instead of an IP address), and the hosting services usually include domain searching and registration services.

As of this writing (May 2008) there are no commercial servers using PHP 6, but if you find one running PHP 5, it should still be able to run all the code in this book.

You'll be running database applications as you advance in this book, so you'll also want the MySQL database installed. Look for MySQL 5.0 or greater, as it has some important features not available in earlier versions.

It is also useful if the service supports phpMyAdmin, a database management system described in Chapter 9, “Using MySQL to Create Databases.” (Almost all servers that offer mySQL support use this tool.)

# Installing Your Own Development Environment

Even if you have access to an online web server, you may want to build a practice server for development. This approach has many advantages:

+   • You can control exactly how the server you install is configured. You can tune it so all the options you want are turned on, and things you don't need are disabled. (I describe how to do this later in this chapter in the section called “Telling Apache about PHP.”)

+   • You can test your programs without exposing them to the entire world. When you install a local server, you usually do not expose it to anyone but yourself. That way people won't snoop around your work until you're ready to expose it.

+   • It's easier to configure development environments to work with local servers than to work with remote ones.

+   • You don't have to be connected to the web while you work. This is especially important if you don't have a high-speed connection.

Most PHP developers create their programs on a local (development) server that is not exposed to the Internet, and then transfer working programs to a remote (production) server to launch the application.

However, installing a web server (and its related programs) can be complex. There are a lot of variables and many things that can go wrong.