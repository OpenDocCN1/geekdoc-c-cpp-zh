significant block of code below is commented out. It's an example of how to utilize the class.

```
import re
import traceback
from jinja2 import Template
from jinja2 import Environment, FileSystemLoader, PackageLoader
e = Environment(loader=FileSystemLoader('~/raspberry/web/templates'))
#template=Template("Hello { name}!")
from cgi import parse_qs,escape
class Raspberry:
    """raspberry web framework.
    example:
    class application(Raspberry):
        urls = [
            ("/", "index"),
            ("/hello/(.*)","hello"),
            ("/jinja/(.*)","jinja"),
            ("/tmpl/(.*)","tmpl"),
            ("/tmpl2/(.*)","mpl2")
        ]
    def GET_index(self):
        return "Main Page"
    def GET_hello(self,name):
        return "Hello, %s!" % name
    def GET_jinja(self,name):
        return str(template.render(name="John Doe"))
    def GET_tmpl(self,name):
        Rtemplate=e.get_template('mytemplate.html')
        return str(Rtemplate.render())
    def GET_tmpl2(self,name):
        Rtemplate=e.get_template('mytemp2.html')
        dict={'name':'will','last':'gunn'} #{dict} in template
        return str(Rtemplate.render(dict=dict))
    template/
    mytemp2.html
    {% if dict %}
    <p>{{dict}}
    <p>{{dict.name}}
    <p>{{dict.will}}
```