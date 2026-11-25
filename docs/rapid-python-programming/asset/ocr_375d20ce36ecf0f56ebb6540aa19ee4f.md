```
if 'aname' in par:
    aname= escape(par['aname'][0])
else:
    aname= 'World'
    start_response(200 OK', [('Content-Type', 'text/html')])
    return ["<p>Hello %(aname)s!</p>" % {'aname':aname}]
if __name__ == '__main__':
    from wsgiref.simple_server import make_server
    srv = make_server('localhost', 8080, hello)
    srv.serve_forever()
```

In this scenario we set query to the “par” variable and plan to return that variable in the form of a dictionary. We can now visit the site at the following address:

**http://127.0.0.1:8080/?aname=William**

The hard reality is that it's relatively easy to write a WSGI application but exceptionally difficult and tedious to write a framework. You would have to think of many things including a URL handler. If it is necessary to write code for every single URL (every page, file, media) , regular expressions would help. You would need to write an interface to the server for load, memory, port, and a 'middleware' to deal with exception handling, request and preprocessing, and last but not least, debugging issues. You will also need some sort of template system, or all your HTML will be encapsulated in python code. Media integration is also an important because 'wsgi' doesn't deal with media very well. It's recommended that you let a webserver such as Apache handle media files. Examples of web frameworks using WSGI PEP 333 are Django, CherryPy, and Pylons. It should be stated that python has a great deal more frameworks out there including: Zope, Quixote, Webware, SkunkWeb and more. Each of these frameworks have their own middleware.

# 12.2.1 Creating a Web framework

Below is a rudimentary scaffolding of a bit of code I called “raspberrypi web framework”. Currently it's missing middleware, ORM and additional error handling features. Additional information about this can be found at: http://github.com/thecount12/raspberryweb.

It's a great jump start to building a web framework from scratch. A