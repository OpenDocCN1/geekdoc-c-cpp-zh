“BlahClass.method(blahObj,arg1)”. Even if you have a method with no arguments, you still have to define a method with the self argument. Here is a practical example:

```
```
#classhello.py
class hello:
def blah(self):
    print "Hello world, again"
a=hello() #pointer location in memory
a.blah() #print method of class
hello().blah() #another way to access the class
```
```

As you can see self exists and it takes no parameters.

Results:

*Hello world, again*
*Hello world, again*

# ### 6.1.4 __init__

The '__init__' method initializes as soon as the object is instantiated. We don't call the method '__init__' (our constructor). We merely pass it arguments. For example:

**Pay ATTENTION to indentation!**

```
```
#classinit.py
class hello:
def __init__(self,name):
    self.name=name
def blah(self):
    print "Hello world, my name is",self.name
a=hello('William')
a.blah()
```
```

Results:

*Hello world, my name is William*

Now pass more arguments:

```
```
#name.py
class hello:
def __init__(self,l,f):
    self.last=l
    self.first=f
```
```