To connect to a network server program running on the same computer you're running telnet on, just use `localhost` as the host name. Here's a command that connects to a server program using port 1234:

```
telnet localhost 1234
```

After telnet fires up, anything you type is sent to the port, and anything received from the port is displayed in the telnet window.

You may have to configure telnet to echo characters that you type so you can see what you're typing. Each telnet program has a different way to do this, so you have to consult the program's help to find out. (Try running `telnet - ?` from the command prompt to get help.)

On Windows Vista and later systems, telnet is disabled by default. To enable it, follow these steps:

+   1. Open the Control Panel.
+      On Windows 7 (and prior systems), choose Start→Control Panel→Programs and Features.
+      On Windows 8, call up the Apps screen by swiping the Start screen and then scroll to the right to reveal the Windows System category. Tap the Control Panel icon.
+   2. Click Turn Windows Features On or Off.
+   3. Check the Telnet Client option.
+   4. Click OK.

After a few moments, your computer will be ready to run telnet.

Telnet is a notoriously insecure protocol. It sends all of its information, including usernames and passwords, in plain text that can be easily intercepted by an intruder listening in on your network. The telnet client is perfectly safe to use for the examples described in this chapter, but I recommend you do not use the telnet client to communicate with applications that require password authentication. Instead, use a more secure program, such as PuTTY (www.putty.org).

# Getting Information about Internet Hosts

One of the most useful Java API classes for network programming is the `InetAddress` class. In the following sections, you discover what this class does and how to use it in a simple program that displays the IP address used for any domain name.