```
```python
item=data.get(key,["/"])[0] # (key,[]) return list same key
return escape(item)
def webpost(self):
    try:
        rbodysize=int(self.environ.get('CONTENT_LENGTH',0))
    except (ValueError):
        rbodysize=0
    request_body=self.environ['wsgi.input'].read(rbodysize)
    d=parse_qs(request_body)
    return d
def webformat(self,data,key):
    item=data.get(key,["/"])[0]
    return escape(item)
class application(Raspberry):
    ahtml=""" <html><form method="post">
    <p>fname: <input type="text" name="fname">
    <p>lname: <input type="text" name="lname">
    <p><input type="submit" value="Submit"></form>
    </html>
    """
    urls = [
        ("/", "index"),
        ("/hello/(.*)", "hello"),
        ("/jinja/(.*)", "jinja"),
        ("/tmpl/(.*)", "tmpl"),
        ("/tmpl2/(.*)", "tmpl2"),
        ("/storage/(.*)", "storage"),
        ("/storage2/(.*)", "storage2"),
        ("/mypost/", "mypost"),
        ("/mypost2/", "mypost2")
    ]
    def GET_index(self):
        return "Main Page"
    def GET_hello(self, name):
        return "Hello, %s!" % name
    def GET_jinja(self,name):
        return str(template.render(name="John Doe"))
```
```