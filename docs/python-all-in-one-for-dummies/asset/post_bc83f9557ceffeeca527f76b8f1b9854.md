
- **IN THIS CHAPTER**
- Understanding classes and objects
- Learning how to create a class
- Initializing an object in a class
- Populating an object's attributes
- Discovering how to give a class methods
- Checking out class inheritance

## Chapter 6

## Doing Python with Class

In the preceding chapter, we talk about functions, which allow you to compartmentalize chunks of code that do specific tasks. In this chapter, you learn about classes, which allow you to compartmentalize code and data. You discover all the wonder, majesty, and beauty of classes and objects (okay, maybe we're overselling things a little there). But classes have become a defining characteristic of modern object-oriented programming languages such as Python.

We're aware we threw a whole lot of techno jargon your way in previous chapters. Don't worry. For the rest of this chapter, we start off assuming that — like 99.9 percent of people in this world — you don't know a class from a pastrami sandwich.

### Mastering Classes and Objects

As you may know, Python is an object-oriented programming language. Object-oriented programming (OOP) has been a major buzzword in the computer world for several decades. The term object stems from the fact that the model resembles objects in the real world in that each object is a thing that has certain attributes and characteristics that make it unique. For example, a chair is an object. Lots of different chairs exist that differ in size, shape, color, and material. But they're all still chairs.

How about cars? We all recognize a car when we see one. (Well, usually.) Even though cars aren't all exactly the same, they all have certain *attributes* (year, make, model, color) that make each unique. They have certain *methods* in common, where a *method* is an action or a thing the car can do. For example, cars all have go, stop, and turn actions that you control in pretty much the same way.

Figure 6-1 shows the concept where all cars (although not identical) have certain attributes and methods in common. In this case, you can think of the class Car as being a factory that creates all cars. After each car is created, it is an independent object. Changing one car has no effect on the other cars or the Car class.

![](img/7f07dcc8ee929b72c94844fa5e6c32d1_223_0.png)

If the factory idea doesn't work for you, think of a class as a type of blueprint. For instance, consider dogs. No, there's no physical blueprint for creating dogs, but there's dog DNA that does pretty much the same thing. The dog DNA can be considered a type of blueprint (like a Python class) from which all dogs are created. Dogs vary in attributes such as breed, color, and size, but they share certain behaviors (methods) such as eating and sleeping. Figure 6-2 shows an example of a class of animal called dog from which all dogs originate.

Even people can be viewed as objects in this manner. For example, perhaps you have a club and want to keep track of its members. Each member is a person, of course. But in code, you can create a `Member` class to store information about each member. Each member would have certain attributes — `user_name`, `full name`, and so forth — and would be an *instance* of the `Member` class. Each instance could also have methods such as `.archive()` to deactivate an account and `.restore()` to reactivate an account. The `.archive()` and `.restore()` methods are behaviors that let you control membership, in much the same way the accelerator, brake, and steering wheel allow you to control a car. Figure 6-3 shows the concept.

![](img/7f07dcc8ee929b72c94844fa5e6c32d1_224_0.png)

![](img/7f07dcc8ee929b72c94844fa5e6c32d1_224_1.png)

The main point is that each instance of a class is an independent object with which you can work. Changing one instance of a class has no effect on the class or on other instances, just as painting one car a different color has no effect on the car factory or on any other cars produced by that factory.

So, going back to initial concepts, all this business of classes and instances stems from a type of programming called object-oriented programming (OOP for short). Python, like any significant, serious, modern programming language, is object-oriented. The main buzzwords you need to get comfortable with are the ones we've harped on in the last few paragraphs:

- **Class**: A piece of code from which you can generate a unique object, where each object is a single instance of the class. Think of a class as a blueprint or factory from which you can create individual objects.
- **Instance**: One unit of data plus code generated from a class as an instance of that class. Each instance of a class is also called an object, just as all the different cars are objects, all created by some car factory (class).
- **Attribute**: A characteristic of an object that contains information about the object. Also called a property of the object. An attribute name is preceded by a dot, as in `member.user_name`, which may contain the user name for one club member.
- **Method**: A Python function associated with the class. A method defines an action that an object can perform. You call a method by preceding the method name with a dot and following it with a pair of parentheses. For example `member.archive()` might be a method that archives (deactivates) the member's membership.

### Creating a Class

You create your own classes. You are free to name the class whatever you want, so long as it's a legitimate name that starts with a letter or underscore and contains no spaces or punctuation. It's customary to start a class name with an uppercase letter to help distinguish classes from variables. To get started, all you need is the word `class` followed by a space, a class name of your choosing, and a colon. For example, to create a new class named Member, use `class Member:`.

To make your code more descriptive, feel free to put a comment above the class definition. You can also put a docstring below the class line, which will show up whenever you type the class name in VS Code. For example, to add comments for your new `Member` class, you might type up the code like this:

```
# Define a new class name Member.
class Member:
    """Create a new member. """
```

That's it for defining a new class. However, it isn't useful until you specify what attributes you want each object that you create from this class to inherit from the class.

### EMPTY CLASSES

If you start a class with class name: and then run your code before finishing the class, you'll actually get an error. To get around that, you can tell Python that you're just not quite ready to finish writing the class by putting the keyword pass below the definition, as in the following code:

```
# Define a new class name Member.
class Member:
    pass
```

In essence, what you're doing there is telling Python "Hey, I know this class doesn't really work yet, but just let it pass and don't throw an error message telling me about it."

### Creating an Instance from a Class

To make it easier to create instances (objects) for you, you give the class an init method. The word init is short for initialize. As a method, it's really just a function defined inside a class. But it must have the specific name __init__ (that's two underscores followed by init followed by two more underscores).

That __init__ is sometimes spoken as “dunder init.” The dunder part is short for double underline.

The syntax for creating an init method is

```
def __init__(self, supplied_prop1, supplied_prop2, ...):
```

In OOP terminology, the __init__ statement is called a constructor because it creates (constructs) the object.

The def is short for define, and __init__ is the name of the built-in Python method that's capable of creating objects from within a class. The self part is just a variable name and is used to refer to the object being created at the moment. You can use the name of your own choosing instead of self. But self would be considered by most a best practice because it's explanatory and customary.

This business of classes is easier to learn and understand if you start simply. So, for a working example, you'll create a class named Member, into which you'll pass a username (uname) and full name (fname) whenever you want to create a member. As always, you can precede the code with a comment. You can also put
