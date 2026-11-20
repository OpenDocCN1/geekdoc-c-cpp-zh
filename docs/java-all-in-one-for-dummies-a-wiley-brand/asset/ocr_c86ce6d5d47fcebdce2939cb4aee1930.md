# # Host names, DNS, and URLs

A host name is a name that's associated with a particular IP address. Host names are created according to the DNS naming standard. If it weren't for DNS, you'd buy books from 205.251.242.54 instead of www.amazon.com, you'd sell your used furniture at 66.135.205.14 instead of on www.ebay.com, and you'd search the web at 74.125.224.70 instead of at www.google.com.

The Internet has an entire network of DNS server computers throughout the world that look up host names and provide the corresponding IP address. When you enter www.dummies.com in the address bar of a web browser, your browser consults a DNS server to find out the IP address for www.dummies.com; then it displays the home page for that address.

Closely related to DNS is URL, which stands for *Uniform Resource Locator*. URL is a naming scheme that can uniquely identify any resource on the Internet. By *resource*, I usually mean *file*. Thus URLs turn the DNS naming system into a huge file system that lets you access any file that's available anywhere on the Internet. It does this by appending file path information to the end of a host name, like this:

```
ftp.someserver.com/pub/myfile.txt
```

This URL refers to a file named *myfile.txt* in a directory named *pub* on a computer identified by the host name *ftp.someserver.com*. I won't deal with URLs in this chapter, but they play a big role in web programming, so be prepared to revisit them in Book VII.

![](bbox=[0.13, 0.58, 0.2, 0.66])

Every computer has a special host name and IP address that's used to identify itself to itself. This host name is *localhost*, and the IP address is *127.0.0.1*. This is all-about-me address is sometimes called the *loopback address*. localhost is an invaluable testing feature because it lets you test networking programs without requiring that you use separate computers. In other words, you can run a client and server program on the same computer by having them both use *localhost* to refer to each other.

# ## telnet

The handy debugging tool telnet can let you check out network programs interactively. It comes free with just about every operating system, though it may not be installed automatically. If you don't have it, you may have to retrieve it from your operating system's discs.

Using telnet is easy. From a command prompt, just type **telnet** followed by the name of the host (or its IP address) and the port number you want to connect to. Here's an example:

```
telnet somecomputer.com 80
```

This command connects to port 80 of *somecomputer.com*.