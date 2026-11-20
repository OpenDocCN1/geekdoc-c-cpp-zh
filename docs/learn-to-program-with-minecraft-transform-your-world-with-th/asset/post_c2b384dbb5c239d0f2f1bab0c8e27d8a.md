
![](img/2b5b059d88b6dd261650731fcdce517a_299_0.png)

![](img/2b5b059d88b6dd261650731fcdce517a_299_1.png)

Figure 12-6: Look at those flowers and that carpet!

### BONUS OBJECTIVE: FANCY VILLAGE

In Mission #71, you created a ghost village in which all the buildings looked about the same. It’s rare to see identical buildings in real towns. Change the ghost village program by creating several classes that inherit from the Building class. You could make a Shop class, a hospital class, and a Restaurant class, for example. Then when you create the objects, you can choose which type of building to create by using the different classes.

## OVERRIDING METHODS AND ATTRIBUTES

It's possible for a subclass to redefine methods and attributes from its superclass. This is useful when you want to use the same name for a method but you want it to behave differently in the subclass.

In "Understanding Inheritance" on page 273, we created a Bird class and a Penguin class. The Penguin class inherited from Bird so it shared all its methods. But penguins can't fly, and their birdcall is more of a quack sound than a chirp. So, we should change the fly() and birdcall() methods to reflect this. Open birdClass.py and add this code:

```python
class Penguin(Bird):
    def swim(self):
        print("swimming")

    def birdcall(self):
        print("sort of a quack")

    def fly(self):
        print("Penguins cannot fly :(")
```

I've made two changes to the Penguin class. I've added a birdcall() method and a fly() method. Because both methods are spelled the same as they are in the Bird superclass, they will override the superclass's methods.

Call the methods by adding this code to birdClass.py:

```python
sarahThePenguin.fly()
sarahThePenguin.birdcall()
```

Now when you run the program, you'll get this output:

```
Penguins cannot fly :(
sort of a quack
```

Overriding a method from a superclass will change what the method does for the subclass but not the superclass. So penguins won't be able to fly, but other birds that inherit from Bird will still be able to fly.

You can also overwrite the __init__() method in a subclass. This means that when the subclass object is created, it can have different attributes or behaviors than the superclass.

For example, let's create a Parrot subclass of Bird in the same file. Parrots can be different colors, so let's include an extra argument in the __init__() method for a color attribute:

```python
class Parrot(Bird):
    def __init__(self, name, wingspan, color):
        self.name = name
        self.wingspan = wingspan
        self.color = color
```

I've included a new __init__() method for the Parrot class that has an extra argument, color, when compared to the original Bird class.

Now when we create a new Parrot object, we can access the color attribute. We can also access the birdcall() and fly() methods because they were inherited from the Bird superclass:

```
birdClass.py
freddieTheParrot = Parrot("Freddie", 12, "blue")
print(freddieTheParrot.color)
freddieTheParrot.fly()
freddieTheParrot.birdcall()
```

This code will output the following:

```
blue
flap
chirp
```

Remember that you can overwrite any method that a subclass inherits from a superclass; you can even overwrite the __init__() method. This gives you a lot of control over objects and their many attributes and methods.

After all the changes we've made to birdClass.py, the final program looks like the following. It's also available in the book's resources at https://www.nostarch.com/pythonwithminecraft/.

```
birdClass.py
class Bird(object):
    def __init__(self, name, wingspan):
        self.name = name
        self.wingspan = wingspan
    def birdcall(self):
        print("chirp")
    def fly(self):
        print("flap")
class Penguin(Bird):
    def swim(self):
        print("swimming")
    def birdcall(self):
        print("Sort of a quack")
    def fly(self):
        print("Penguins cannot fly :(")
class Parrot(Bird):
    def __init__(self, name, wingspan, color):
        self.name = name
        self.wingspan = wingspan
        self.color = color
```

```
gardenBird = Bird("Geoffrey", 12)
gardenBird.birdcall()
gardenBird.fly()
sarahThePenguin = Penguin("Sarah", 10)
sarahThePenguin.swim()
sarahThePenguin.fly()
sarahThePenguin.birdcall()
freddieTheParrot = Parrot("Freddie", 12, "blue")
print(freddieTheParrot.color)
freddieTheParrot.fly()
freddieTheParrot.birdcall()
```

You'll try overriding methods and attributes in the next mission.

## MISSION #73: GHOST TREE

You've created several forms of ghost buildings. Let's take it to the next level and create a ghost tree. That's an amazing idea, but how can we do it? The Building class is for buildings, which have walls and ceilings—trees don't have walls or ceilings. Worry not! You can work around this by modifying your ghost building class.

Like the ghost buildings, the ghost tree will appear and disappear using the build() and clear() methods. But the methods need to work differently because trees look different from houses. So, you need to create a class that inherits from the building class and then override the build() and clear() methods.

To get you started, I've grabbed the function that creates a tree from the forest.py file (page 149) and put it in Listing 12-6. Copy it into a new file called ghostTree.py in the classes folder.

```
from mcpi.minecraft import Minecraft
mc = Minecraft.create()

# Paste the ghosthouse.py program here
# Create a Tree class here

def growTree(x, y, z):
    """
    Creates a tree at the coordinates given """
    wood = 17
    leaves = 18

    # Trunk
    mc.setBlocks(x, y, z, x, y + 5, z, wood)

    # Leaves
    mc.setBlocks(x - 2, y + 6, z - 2, x + 2, y + 6, z + 2, leaves)
    mc.setBlocks(x - 1, y + 7, z - 1, x + 1, y + 7, z + 1, leaves)

    # Create build() and clear() methods for the Tree class here
```

To finish the program, copy and paste the code for the Building class from ghostHouse.py into the new file. Then create a new class called Tree that inherits from the Building class. Inside the Tree class, add a build() method and a clear() method to override the methods from the Building class and build a tree instead of a house. Make sure you include the self argument in front of the attributes in the final growTree() method.

After you've created the program, make a Tree object called ghostTree. Call the build() method to make the tree appear, wait a bit, and then make it vanish using clear().

Figure 12-7 shows the result of my program.

![](img/2b5b059d88b6dd261650731fcdce517a_303_0.png)

![](img/2b5b059d88b6dd261650731fcdce517a_303_1.png)

Figure 12-7: That's a spooky tree!

## BONUS OBJECTIVE: GHOST FOREST

Modify the code in ghostforest.py to build a ghost forest. What kinds of treasures do you think you could find in a ghost forest?

## WHAT YOU LEARNED

You just learned the basics of one of the most important concepts in programming today: object-oriented programming! You learned how to write a class and create objects, and you learned how to use inheritance to customize classes and object behavior. You'll be able to apply this very useful skill not only in Minecraft but also in any kind of programming adventure that you choose to go on to next!

## AFTERWORD

![](img/2b5b059d88b6dd261650731fcdce517a_305_0.png)

This is a momentous occasion. You've just finished the book. It's been a long journey, for me and for you! Since I started writing this book, I've grown several beards, lived in three different cities, and found out that bananas don't produce seeds. Honestly, I've had so much fun writing this thing. At moments it was hard and tiring, but I stuck with it because I wanted you to read it.

Since you started this book, you've covered a lot of ground. You've learned about the fundamentals of programming in Python and made some really cool programs that use these concepts to do amazing things in Minecraft. You've learned about variables, math operations, strings, input, Booleans, if statements, while and for loops, functions, lists, and dictionaries, modules, files, and classes. You may have been a complete beginner when you started this book, but with this knowledge, you'll be capable of doing some really advanced things in Python.
