object that may or may not be explicitly derived.

class KungFu(Object):

In Python a class that is derived from the 'superclass' is called the 'subclass'. Let's inherent from the parent class in the example below.

```
#kungfu.py
class KungFu(object):
    mystr = "the master"
    pass
class Master(KungFu):
    pass
teacher=Master.mystr
print teacher
```

# Results:

The master

Now override attribute value in subclass.

```
#kungfu1.py
class KungFu(object):
    mystr = "the master"
class Master(KungFu):
    mystr = "Student is not the master"
teacher=Master.mystr
print teacher
```

# Results:

Student is not the master

Execute method from parent class inside subclass.

```
#kungfu2.py
class KungFu(object):
    mystr = "the master"
    def crane(self):
        print "crane kick"
class Master(KungFu):
    mystr = "Student is not the master"
teacher=Master()
teacher.crane()
```