
How about cars? We all recognize a car when we see one. (Well, usually.) Even though cars aren’t all exactly the same, they all have certain attributes (year, make, model, color) that make each unique. They have certain methods in common, where a method is an action or a thing the car can do. For example, cars all have go, stop, and turn actions you can control pretty much the same in each one.

Figure 6-1 shows the concept where all cars (although not identical) have certain attributes and methods in common. In this case, you can think of the class “cars” as being sort of a factory that creates all cars. After it’s created, each car is an independent object. Changing one car has no effect on the other cars or the Car class.

![](img/dcee1ad8be3cf272156328b546ca6285_231_0.png)

If the factory idea doesn't work for you, think of a class as type of blueprint. For instance, take dogs. No, there is no physical blueprint for creating dogs. But there is some dog DNA that pretty much does the same thing. The dog DNA can be considered a type of blueprint (like a Python class) from which all dogs are created. Dogs vary in the attributes like breed, color, and size, but they share certain behaviors (methods) like “eat” and “sleep.” Figure 6-2 shows an example where there is a class of animal called Dog from which all dogs originate.

Even people can easily be viewed as objects in this manner. In your code, you could create a Member class with which you manage your site members. Each member would have certain attributes, such as a username, full name, and so forth. You could also have methods such as .archive() to deactivate an account and .restore() to reactivate an account. The .archive() and .restore() methods are behaviors that let you control membership, in much the same way the accelerator, brake, and steering wheel allow you to control a car. Figure 6-3 shows the concept.

![](img/dcee1ad8be3cf272156328b546ca6285_232_0.png)

![](img/dcee1ad8be3cf272156328b546ca6285_232_1.png)

The main point is that each instance of a class is its own independent object with which you can work. Changing one instance of a class has no effect on the class or on other instances, just as painting one car a different color has no effect on the car factory or on any other cars produced by that factory.

All this business of classes and instances stems from a type of programming called object-oriented programming (OOP for short). It’s been a major concept in the biz for a few decades now. Python, like any significant, serious, modern programming language is object-oriented. The main buzzwords you need to get comfortable with are the ones I’ve harped on in the last few paragraphs:

- Class: A piece of code from which you can generate a unique object, where each object is a single instance of the class. Think of it as a blueprint or factory from which you can create individual objects.
- Instance: One unit of data plus code generated from a class as an instance of that class. Each instance of a class is also called an object just like all the different cars are objects, all created by some car factory (class).
- Attribute: A characteristic of an object that contains information about the object. Also called a property of the object. An attribute name is preceded by dot, as in member.user_name which may contain the username for one site member.
- Method: A Python function that’s associated with the class. It defines an action that object can perform. In an object, you call a method by preceding the method name with a dot, and following it with a pair of parentheses. For example member.archive() may be a method that archives (deactivates) the member’s account.

## Creating a Class

You create your own classes like you create your own functions. You are free to name the class whatever you want, so long as it’s a legitimate name that starts with a letter and contains no spaces or punctuation. It’s customary to start a class name with an uppercase letter to help distinguish classes from variables. To get started, all you need is the word class followed by a space, a class name of your choosing, and a colon. For example, to create a new class named Member, use class Member:

To make your code more descriptive, feel free to put a comment above the class definition. You can also put a docstring below the class line, which will show up whenever you type the class name in VS Code. For example, to add comments for your new Member class, you might type up the code like this:

```
# Define a new class name Member.
class Member:
    """ Create a new member. """
```

### EMPTY CLASSES

If you start a class with `class name:` and then run your code before finishing the class, you’ll actually get an error. To get around that, you can tell Python that you’re just not quite ready to finish writing the class by putting the keyword `pass` below the definition, as in the following code.

```
# Define a new class name Member.
class Member:
    pass
```

In essence, what you’re doing there is telling Python “Hey I know this class doesn’t really work yet, but just let it pass and don’t throw an error message telling me about it.”

That’s it for defining a new class. However, it isn’t useful until you specify what attributes you want each object that you create from this class to inherit from the class.

### How a Class Creates an Instance

To grant to your class the ability to create instances (objects) for you, you give the class an `__init__` method. The word `init` is short for **initial**ize. As a method, it’s really just a function that’s defined inside of a class. But it must have the specific name `__init__` — that’s two underscores followed by `init` followed by two more underscores.

![](img/dcee1ad8be3cf272156328b546ca6285_234_0.png)

That `__init__` is sometimes spoken as “dunder init.” The dunder part is short for double underline.

The syntax for creating an init method is:

```
def __init__(self, suppliedprop1, suppliedprop2, ...)
```

The `def` is short for `define`, and `__init__` is the name of a built-in Python method that’s capable of creating objects from within a class. The `self` part is just a variable name, and it is used to refer to the object being created at the moment. You can use the name of your own choosing instead of `self`. But `self` would be considered by most a good “best practice” since it’s explanatory and customary.

This whole business of classes is easier to learn and understand if you start off simply. So, for a working example, let’s create a class named Member, into which you will pass a username (uname) and full name (fname) whenever you want to create a member. As always, you can precede the code with a comment. You can also put a docstring (in triple quotation marks) under the first line both as a comment but also as an IntelliSense reminder when typing code in VS Code:

```
# Define a class named Member for making member objects.
class Member:
    """ Create a member from uname and fname """
    def __init__(self, uname, fname):
```

When that def __init__ line executes, you have an empty object, named self, inside of the class. The uname and fname parameters just hold whatever data you pass in, and you’ll see how that works in a moment.

An empty object with no data doesn’t do you much good. What makes an object useful is the information it contains that’s unique to that object (its attributes). So, in your class, the next step is to assign a value to each of the object’s attributes.

### Giving an Object Its Attributes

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
