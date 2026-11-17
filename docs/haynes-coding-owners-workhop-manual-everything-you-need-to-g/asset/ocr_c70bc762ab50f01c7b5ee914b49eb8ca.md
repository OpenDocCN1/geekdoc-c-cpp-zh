# # 'socket' module

Network programming is an entire topic of its own and warrants a whole book, but we’ll show you the essentials here which you can use later with other modules for specific jobs. If you want your Python programs to access another computer on a network – be it a local network in your home or office, or the worldwide internet – then you need to establish a connection to a ‘socket’ on that other computer.

Let’s take web browsing as an example. When you fire up your browser and go to a website like http://haynes. com, your computer establishes a network connection to a socket on the computer that hosts the Haynes website. Now your computer and the computer hosting the Haynes website (the web server) can talk to each other over the network, with both computers sending and receiving data.

Your web browser kicks off the process by saying to the web server: ‘Hi there, I’m a web browser. Can you send me your base (/) page data please?’ The Haynes web server processes the request and sends back HTML, CSS and other data. When the user clicks a link in the browser, the process is repeated, but your browser asks for a specific page rather than just the base (/) starting page.

Here’s a Python program that does this job. It connects to a network socket on an internet web server, sends and receives data over the socket, and prints the results to the screen:

```
LISTING 105:
1 import socket
2 # Prepare a network socket connection
3 mysock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
4 # Connect to NetBSD's web server computer on port 80
5 mysock.connect(("www.netbsd.org", 80))
6 # Send a request for the base (/) page
7 mysock.send(b"GET / HTTP/1.0\n\n")
8 # Receive 1024 bytes (1 kilobyte)
9 res = mysock.recv(1024)
10 # of data from the server
11 while res != b"":
12 print(res)
13 res = mysock.recv(1024)
```

On line 3 here, we create a new socket connection called ‘mysock’ and provide a couple of parameters; you don’t

![](bbox=[0.5, 0.06, 0.93, 0.3])

Here’s a very rudimentary Python web browser (well, HTML getter). From Listing 105, showing the HTML code that makes up www.netbsd.org. It demonstrates how we can connect to remote systems.

need to concern yourself with what they mean (it gets very complicated very quickly!) but they’re all we need for a simple connection to another machine. On line 5, we then attach this socket to a specific computer on the internet – namely the server that hosts the NetBSD website, www. netbsd.org. We connect to port 80 on that computer, which is used for sending website data. (Other ports are used for email, messaging and other services.)

Why the NetBSD website in this example? It’s a simple web page designed to be read by many different browsers and computers, so it works well with our code. You can try changing it to other websites when you run the program (you don’t need the ‘http://’ prefix), but your results will vary. At least with the NetBSD site, we get back some HTML that we can understand.

> In Listing 105, the double brackets (“(” and “)”) on line 5 may have thrown you a bit. The ‘mysock. connect’ function obviously needs two parameters – the computer to connect to, and the port number – so why can’t we just specify them in a single pair of brackets like usual? This is because the ‘connect’ function expects those parameters as a tuple. We know that the values inside a tuple are surrounded by brackets by brackets, so the inner brackets there are for the tuple itself. The outer brackets are for sending parameters to the function as usual.