You might need to change just two parameters so that you can start Apache for the first time: the name of the server and the address and port to which it is listening. The name of the server is the one Apache will use when it needs to refer to itself (for example, when redirecting requests).

Apache can usually figure out its server name from the IP address of the machine, but not always. If the server does not have a valid DNS (domain name service) entry, you might need to specify one of the IP addresses of the machine. If the server is not connected to a network (you might want to test Apache on a standalone machine), you can use the value 127.0.0.1, which is the loopback address. The default port value is 80. You might need to change this value if a server is already running in the machine at port 80 or if you do not have administrator permissions—on Linux/UNIX and Mac OS X systems, only the root user can bind to privileged ports (those with port numbers lower than 1024).

You can change both the listening address and the port values with the Listen directive. The Listen directive takes either a port number or an IP address and a port, separated by a colon. If you specify only the port, Apache listens on that port at all available IP addresses in the machine. If you provide an additional IP address, Apache listens on only that address and port combination. For example, Listen 80 tells Apache to listen to requests at all IP addresses on port 80. Listen 10.0.0.1:443 tells Apache to listen at only 10.0.0.1 on port 443.

The ServerName directive enables you to define the name the server will report in any self-referencing URLs. The directive accepts a DNS name and an optional port, separated by a colon. Make sure that ServerName has a valid value. Otherwise, the server will not function properly; for example, it will issue incorrect redirects.

On Linux/UNIX and Mac OS X platforms, you can use the User and Group directives to specify which user and group IDs the server will run as. The nobody or www-data user is a good choice for most platforms. However, there are problems in the HP-UX platform with the nobody user ID, so you must create and use a different user ID, such as www.

# Starting Apache

To start Apache on Linux/UNIX, execute the following command:

```
/usr/local/apache2/bin/apachectl start
```

If Apache listens on a port lower than 1024, you'll need to elevate your account privileges using su or sudo, like so:

```
sudo /usr/local/apache2/bin/apachectl start
```

Mac OS X users can type the following at the prompt:

```
/usr/sbin/httpd
```