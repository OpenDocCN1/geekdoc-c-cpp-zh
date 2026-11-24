This whole businesses of classes is easier to learn and understand if you start off simply. So, for a working example, let’s create a class named Member, into which you will pass a username (uname) and full name (fname) whenever you want to create a member. As always, you can precede the code with a comment. You can also put a docstring (in triple quotation marks) under the first line both as a comment but also as an IntelliSense reminder when typing code in VS Code:

```
# Define a class named Member for making member objects.
class Member:
    """ Create a member from uname and fname """
    def __init__(self, uname, fname):
```

When that def __init__ line executes, you have an empty object, named self, inside of the class. The uname and fname parameters just hold whatever data you pass in, and you’ll see how that works in a moment.

An empty object with no data doesn’t do you much good. What makes an object useful is the information it contains that’s unique to that object (its attributes). So, in your class, the next step is to assign a value to each of the object’s attributes.

# Giving an Object Its Attributes

Now that you have a new, empty Member object, you can start giving it attributes and populate (store values in) those attributes. For example, let’s say you want each member to have a username attribute that contains the user’s username (perhaps for logging in). You have a second attribute named fullname, which is the member’s full name. To define and populate those attributes use

```
self.username = uname
self.fullname = fname
```

The first line creates an attribute named username for the new instance (self) and puts into it whatever was passed into the uname attribute when the class was called. The second line creates an attribute named fullname for the new self object, and puts into it whatever was passed in as the fname variable. Add in a comment and the whole class may look like this:

```
# Define a new class name Member.
class Member:
    """ Create a new member. """
    def __init__(self, uname, fname):
    # Define attributes and give them values.
```