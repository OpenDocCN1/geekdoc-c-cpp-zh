**BONUS OBJECTIVE: HOME IMPROVEMENT**

At the moment, the ghost house is very basic. Using the amazing Python skills you've learned in this book, add whatever you want to the build() function to customize your house.

# RETURNING VALUES WITH METHODS

Like functions, methods can also return values, or an object's attributes, using the return keyword. For example, let's say we want to convert Fluff the cat's weight from kilograms to grams. A kilogram is equal to 1000 grams, so to make the conversion, you multiply the weight attribute by 1000 and return it. Add the following getWeightInGrams() method to the Cat class in catClass.py:

```
class Cat(object):
    def __init__(self, name, weight):
        self.name = name
        self.weight = weight

    def getWeightInGrams(self):
        return self.weight * 1000
```

To output the value returned by the method, you create an object and call the method. In the following code, the fluff object is used, and the method is called inside a print() function to get the cat's weight in grams:

```
fluff = Cat("Fluff", 4.5)
print(fluff.getWeightInGrams())
```

Now when you run the file, it will output the following:

4500

In the next mission, we'll extend the ghost house program to include a method that returns information about the building.

# MISSION #70: GHOST CASTLE

I have all kinds of names in mind for the different places I've built in my Minecraft world: the beach house, the plant farm, the animal farm, the storage room, the palace, the underwater palace, the underwater palace, and loads more. The problem is that the names only exist in my head! With classes, you can create attributes like location and size for things you build, as you saw in Mission #69 (page 263). You can also include names!