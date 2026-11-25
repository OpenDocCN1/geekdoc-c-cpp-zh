# FILE
/usr/lib/python2.6/cgitb.py
MODULE DOCS
http://docs.python.org/library/cgitb
DESCRIPTION

To enable this module, do:
import cgitb; cgitb.enable()
at the top of your script. The optional arguments to enable() are:
display - if true, tracebacks are displayed in the web browser
logdir - if set, tracebacks are written to files in this directory
context - number of lines of source code to show for each stack frame
format - 'text' or 'html' controls the output format
By default, tracebacks are displayed but not saved, the context is 5 lines
and the output format is 'html' (for backwards compatibility with the
original use of this module
Alternatively, if you have caught an exception and want cgitb to display it
for you, call cgitb.handler(). The optional argument to handler() is a
3-item tuple (etype, evalue, etb) just like the value of sys.exc_info().
The default handler displays output as HTML.

# CLASSES
HOOK
class Hook
...

Very simply, we pull values from the form and assign them to a variable.
Here is an example of retrieving a user name and password.

```
#pform2.py
print "Content-type:text/html\n\n"
print """
<html>
<form action="pform2.py" method="get">
Username: <input type="text" name="username"> <br>
Password: <input type="text" name="password">
<input type="submit" value="Submit">
</form>
"""
```

It might be best to change password type="hidden". Make this change and
process the form again.

```
#pform2.py
import cgi,cgitb
#form=cgi.FieldStorage()
```