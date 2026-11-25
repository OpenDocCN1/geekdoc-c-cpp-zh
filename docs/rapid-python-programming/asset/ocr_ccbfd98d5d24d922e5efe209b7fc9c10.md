```
return "interesting"
if __name__ == '__main__':
    from wsgiref import simple_server
    httpd = simple_server.make_server('192.168.1.126', 8080, application)
    try:
        httpd.serve_forever()
    except KeyboardInterrupt:
        pass
```

# 12.2.2 Summary

Creating web frameworks is both rewarding and challenging. These are some features included in frameworks.

+   - Paste or equivalent
+   - ORM - SQLAlchemy
+   - Forms function
+   - Improved Template feature
+   - /static/ development for media such as CSS and Javascript
+   - Cache
+   - threading
+   - memory management

# 12.2.3 Exercises

+   1. Substitute base64 with md5
+   2. Substitute SQLite with MySQL
+   3. create 'username' and password authentication using a form and store authentication credentials in a database.

# 13 Django

# 13.1 Django

You have learned quite a bit in the last few chapters about python and the web. This chapter focuses on building a comprehensive web site rapidly without the crux and nuisance of repeating repetitive programming tasks that often accompany the creation and maintenance of a web site. To achieve this