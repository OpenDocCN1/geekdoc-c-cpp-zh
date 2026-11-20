
## 12 GETTING CLASSY WITH OBJECT-ORIENTED PROGRAMMING

![](img/2b5b059d88b6dd261650731fcdce517a_279_0.png)

Reusability is a very important aspect of programming. It saves time and effort. You’ve seen this with loops and functions, and now you’ll learn about object-oriented programming.

Object-oriented programming is an approach to programming that groups functions and variables together to create classes. Each class can be used to create objects that share the same variables and functions as the class. You can create many objects from the same class, making the class’s variables and functions reusable.

When a function is part of a class, it’s called a method, and a variable that’s part of a class is called an attribute.

In this chapter, you’ll learn object-oriented programming and use classes to reuse code. Mastering object-oriented programming and classes makes building programs a breeze, and you can even use object-oriented programming to make games. In the missions in this chapter, you’ll use classes to make some basic programs. You’ll start by creating a simple building, but soon you’ll build an entire town.

### OBJECT-ORIENTED BASICS

Object-oriented programming is very popular, and you can use it to create all kinds of cool software, but it can be a tricky concept to understand. Let's relate it to something that's more familiar: you.

You're a person. You have a number of methods: you can eat, breathe, sleep, count to 10, and do lots of other things. You also have attributes: name, age, height, shoe size, and so on.

Your friend Mary has the same methods as you: she too can eat, breathe, sleep, count to 10, and do lots of other things. She also has the same attributes (name, age, and so on), although they contain different values.

In fact, everyone has these methods and attributes. You can describe people as a class. You and Mary are both people, so you could say you are both objects in the Person class.

In object-oriented programming, objects are called instances of a class. All objects share the methods and attributes of the class, but the values of the attributes can be different for each object.

Let's jump into Python and make a class.

### CREATING A CLASS

You'll start by creating a class and then create all your objects from that class. To create a class, you use the class keyword, the name you want to call the class, and the object class in parentheses (I'll explain the object class in "Inheriting a Class" on page 274):

```
class ClassName(object):
    def __init__(self):
        # Body of init
```

It's good practice to capitalize the names of your classes. This makes it easier to tell the difference between classes and functions, which should start with a lowercase letter.

When you create a new class, you need to include the __init__() method and pass in self as an argument. The self argument is required by every method in a class. It references the class method belongs to. The __init__() method tells Python what you want the class to do when you use it for the first time in a program. This is called initializing the class, which is what __init__() is short for.

For example, let's create a class called Cat and then make some cat objects. The Cat class will store two attributes for each cat, their name and their weight in kilograms. Each cat object will have its own name and weight values. Open a new file in IDLE's text editor and save it as catClass.py in a new folder called classes. Enter the following code to create a class called cat:

```
class Cat(object):
    def __init__(self, name, weight):
        self.name = name
        self.weight = weight
```

### CREATING AN OBJECT

Using the newly created class, let’s create some cat objects, or instances of the Cat class.

Initializing an object is similar to creating a variable. To initialize an object, you enter the name of the object, an equal sign (=), and the class name. You pass arguments to the class in parentheses, just as you do with a function call.

For example, let’s adopt a cat and name it Fluff. Using the Cat class, we can create a cat object called fluff by adding the following code on the last line of catClass.py (notice that it’s not indented):

```
catClass.py

class Cat(object):
    def __init__(self, name, weight):
        self.name = name
        self.weight = weight

fluff = Cat("Fluff", 4.5)
```

When you create an object, the number of arguments you provide depends on the arguments in its __init__() function. Here we include two arguments, one for name ("Fluff") and one for weight (4.5). You don’t need to include the self argument when creating an object because the self argument is added automatically by Python.

Creating an object is also known as calling a constructor. The __init__() method is often referred to as a constructor because it constructs a class when called. The __init__() method is a special type of method because you don’t reference it by name. Instead, it runs when you create an object using the name of the class. For example, here the code fluff = Cat("Fluff", 4.5) calls the __init__() method, which constructs a Cat object called fluff.

Next, you’ll learn how to access the fluff object’s attributes.

### ACCESSING ATTRIBUTES

You can access the attributes of an object to get more information about that object. For example, add the following code to catClass.py after the fluff object to print the weight attribute of the fluff object:

```
catClass.py

print(fluff.weight)
```

The value that prints when you run the program should be 4.5, because that's what you set the weight attribute to when you created the object.

Notice that we're using dot notation between the object's name, fluff, and the weight attribute. The dot means you want to use the attribute that belongs to a specific object. In this case, the value of the weight attribute belongs to the fluff object. Whenever you get or set the value of an object's attribute, you use dot notation.

You can change the value of an attribute as you would any other variable—by using an equal sign (=). For example, let's change Fluff's weight to 5 because he gained weight during the winter holidays. We do this by changing the weight attribute in the fluff object to 5:

```
catClass.py
fluff.weight = 5
```

Now whenever you access the weight attribute on the fluff object, it will be 5.

Using the knowledge you now have about making a class and creating an instance of it, let's make some cool stuff in Minecraft.

### MISSION #68: LOCATION OBJECTS AS

Throughout the book, you've stored locations, such as your house, a castle, or a palace, in your Minecraft world. You've used variables, lists, tuples, and dictionaries to do this in a variety of ways.

You can also create and store related information, like locations, using object-oriented programming. For example, you can use objects to store the coordinates of a bunch of different locations.

Each location has an x-, y-, and z-coordinate, but the values for each location are different. By creating a location class, you can store and access the coordinates of different locations. That will help you keep track of all the awesome things you build in Minecraft. You'll be able to easily access the coordinates of all your Minecraft creations so you can teleport the player to them in an instant!

Listing 12-1 contains the start of the Location class. When the code is finished, it can be used to store the coordinates of a location in a single object. Copy the code into a new file called locationClass.py in the classes folder.

```
locationClass.py
from mcpi.minecraft import Minecraft
mc = Minecraft.create()

class Location(object):
    def __init__(self, x, y, z):
        self.x = x
        # Add the y and z attributes here

bedroom = Location(64, 52, -8)
mc.player.setTilePos(bedroom.x, bedroom.y, bedroom.z)
```
