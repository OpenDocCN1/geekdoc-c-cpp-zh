
## BONUS OBJECTIVE: HOME IMPROVEMENT

At the moment, the ghost house is very basic. Using the amazing Python skills you've learned in this book, add whatever you want to the build() function to customize your house.

## RETURNING VALUES WITH METHODS

Like functions, methods can also return values, or an object's attributes, using the return keyword. For example, let's say we want to convert Fluff the cat's weight from kilograms to grams. A kilogram is equal to 1000 grams, so to make the conversion, you multiply the weight attribute by 1000 and return it. Add the following getWeightInGrams() method to the Cat class in catClass.py:

```python
class Cat(object):
    def __init__(self, name, weight):
        self.name = name
        self.weight = weight

    def getWeightInGrams(self):
        return self.weight * 1000
```

To output the value returned by the method, you create an object and call the method. In the following code, the fluff object is used, and the method is called inside a print() function to get the cat's weight in grams:

```python
fluff = Cat("Fluff", 4.5)
print(fluff.getWeightInGrams())
```

Now when you run the file, it will output the following:

4500

In the next mission, we'll extend the ghost house program to include a method that returns information about the building.

## MISSION #70: GHOST CASTLE

I have all kinds of names in mind for the different places I've built in my Minecraft world: the beach house, the plant farm, the animal farm, the storage room, the palace, the underwater palace, the underwater palace, and loads more. The problem is that the names only exist in my head! With classes, you can create attributes like location and size for things you build, as you saw in Mission #69 (page 263). You can also include names!

Let's name the ghost house and have Python remember it for us. We'll update the Building class from Mission #69 to add an extra method that returns the name of the building. Copy Listing 12-3 into a new file called ghostCastle.py in the classes folder.

```python
from mcpi.minecraft import Minecraft
mc = Minecraft.create()

# import time

class NamedBuilding(object):
    def __init__(self, x, y, z, width, height, depth, name):
        self.x = x
        self.y = y
        self.z = z

        self.width = width
        self.height = height
        self.depth = depth

        self.name = name

    def build(self):
        mc.setBlocks(self.x, self.y, self.z,
                     self.x + self.width, self.y + self.height,
                     self.z + self.depth, 4)
        mc.setBlocks(self.x + 1, self.y + 1, self.z + 1,
                     self.x + self.width - 1, self.y + self.height - 1,
                     self.z + self.depth - 1, 0)

    def clear(self):
        mc.setBlocks(self.x, self.y, self.z,
                     self.x + self.width, self.y + self.height,
                     self.z + self.depth, 0)

    def getInfo(self):
        # Add the body of the getInfo() method here

        pos = mc.player.getTilePos()
        x = pos.x
        y = pos.y
        z = pos.z
        ghostCastle = NamedBuilding(x, y, z, 10, 16, 16, "Ghost Castle")
        ghostCastle.build()
        mc.postToChat(ghostCastle.getInfo())

time.sleep(30)
ghostCastle.clear()
```

Listing 12-3: NamedBuilding is very similar to the Building class, except it has an extra attribute called name and an extra method that returns a description of the building.

First, I changed the name of the class to NamedBuilding so we won't confuse it with the Building class from the previous mission ①. I've added an extra argument and attribute to the constructor called name ②. The argument allows you to give a name to the building, and the constructor assigns the name to the name attribute ③.

Your mission is to add a method called getInfo() to the new class NamedBuilding that returns the name and position of the building. I've added the start of the getInfo() method for you at ④. You just need to add the body. The getInfo() method is called on the ghostCastle object at ⑤ so it outputs the string returned by the method to the Minecraft chat. For example, if the ghost castle is located at x = -310, y = 64, z = 1081, the getInfo() method should return the string "ghost Castle's location is at -310, 64, 1081".

Figure 12-3 shows my working program. Although the ghost castle is taller, it looks like the house from Mission #69. This is because the build() methods are the same for both, but feel free to change your version of the code so your building looks more like a castle.

![](img/2b5b059d88b6dd261650731fcdce517a_290_0.png)

Figure 12-3: The description of the ghost castle is displayed.

## BONUS OBJECTIVE: A WARM WELCOME

Wouldn't it be cool if the name of any building you walked into in the chat automatically? Well, it's possible, but it's a bit challenging. If you want to try this, you can use the showerpy program from Mission #32 (page 120) as a starting point. The file should be in your iStatements folder. You can use the program to detect the coordinates of the player and, if they're inside the building, call the building object's getInfo() method.

## CREATING MULTIPLE OBJECTS

You can make several objects from the same class by creating objects with different names using the same class constructor (remember that constructor is another name for the `__init__()` method). For example, let's say we found a second cat named Stella who is now friends with Fluff. Open `catClass.py`

```python
class Cat(object):
    def __init__(self, name, weight):
        self.name = name
        self.weight = weight

fluff = Cat("Fluff", 4.5)
stella = Cat("Stella", 3.9)
```

Now we have two cat objects, fluff and stella. Each has the same attributes, name and weight, but with different values.

Add the following code to `catClass.py` to print the cats' names:

```python
print(fluff.name)
print(stella.name)
```

When you run the file, you'll get this output:

```
Fluff
Stella
```

The two cat objects also have access to the same methods. Both can call the `eat()` function. Add this code to `catClass.py`:

```python
fluff.eat("tuna")
stella.eat("cake")
```

And the output will look like this:

```
Fluff is eating tuna
Stella is eating cake
```

Writing a class makes creating lots of objects very easy. Let's try creating multiple objects with Minecraft!

## MISSION #71: GHOST TOWN

What's scarier than one ghost house? That's right, two ghost houses. But three ghost houses would be even scarier. And more than three ghost houses? I need to stop thinking about this, or I won't get any sleep tonight!

In Mission #69 (page 263), you made a class that builds a house that disappears. Now you can create several objects using the same class, and Python will remember each of the object’s attributes and methods. You can make as many houses as you want, and you can make them appear and disappear with ease.

Your mission is to create four or more ghost house objects and arrange them in a village. After a certain amount of time, make them all disappear and reappear elsewhere on the map, just like a real ghost town.

Open ghostHouse.py in IDLE—we’ll use this as a base. When you created a house in the ghostHouse.py program, your code should have looked like this:

```python
ghostHouse = Building(17, 22, -54, 10, 6, 8)
ghostHouse.build()
time.sleep(30)
ghostHouse.clear()
```

Save ghostHouse.py as a new file called ghostVillage.py, and then create three or more objects in the file using the Building class to build the village. To help you get started, I’ve created a second object called shop in Listing 12-4. I’ve also set the variables x, y, and z to hold the player’s current position, which we find using player.getTilePos(). This makes it easier to build the village all around you.

```python
pos = mc.player.getTilePos()
x = pos.x
y = pos.y
z = pos.z
ghostHouse = Building(x, y, z, 10, 6, 8)
shop = Building(x + 12, y, z, 8, 12, 10)
# Create more ghost building objects here
ghostHouse.build()
shop.build()
# Build more ghost building objects here
time.sleep(30)
ghostHouse.clear()
shop.clear()
```

Listing 12-4: Creating multiple ghost building objects

Figure 12-4 shows my ghost village. After 30 seconds, the ghost buildings suddenly disappear.
