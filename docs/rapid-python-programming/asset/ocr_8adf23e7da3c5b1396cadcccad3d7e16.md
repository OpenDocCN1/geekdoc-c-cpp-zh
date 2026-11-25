```
```python
print cur.fetchall()
cur.close()
con.close()
```
```

Notice the last line closes the cursor and the connection.

# ### 11.2.3 Exercises

+   1. Create a really simple chat server with sockets
+   2. Create family address book with names, phone numbers, addresses, etc...

# # 12 CGI, WSGI Framework Development

# ## 12.1 CGI

CGI is the quick and dirty way to bring your applications to the web. The "Common Gateway Interface" (CGI) is an Internet standard that defines how web server software generates pages using a programming language or scripting languages. Perl was the most common scripting language used for this. However nearly any language can be used. Most languages have libraries that can use the CGI, but even a Unix bash script can be used to build pages. For instructions on how to setup Apache on Mac visit this url: http://www.cgi101.com/book/connect/mac.html. For windows or linux visit http://www.apache.org

Below is an example of a bash script:

```
```bash
#!/bin/bash
echo "Content-type: text/html\n"
echo "<html>"
echo "<p>Hello world"
echo "</html>"
```
```

*Here is an example of a python script:*

```
```python
#!/usr/bin/python
#firstweb.py
print 'Content-type: text/html\n\n'
print "hello world"
```
```

The primary thing here is "Content-type" and "print" statement. In Apache