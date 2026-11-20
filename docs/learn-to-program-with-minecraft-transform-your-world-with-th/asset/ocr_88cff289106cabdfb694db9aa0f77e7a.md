First, I changed the name of the class to NamedBuilding so we won't confuse it with the Building class from the previous mission ①. I've added an extra argument and attribute to the constructor called name ②. The argument allows you to give a name to the building, and the constructor assigns the name to the name attribute ③.

Your mission is to add a method called getInfo() to the new class NamedBuilding that returns the name and position of the building. I've added the start of the getInfo() method for you at ④. You just need to add the body. The getInfo() method is called on the ghostCastle object at ⑤ so it outputs the string returned by the method to the Minecraft chat. For example, if the ghost castle is located at x = -310, y = 64, z = 1081, the getInfo() method should return the string "ghost Castle's location is at -310, 64, 1081".

Figure 12-3 shows my working program. Although the ghost castle is taller, it looks like the house from Mission #69. This is because the build() methods are the same for both, but feel free to change your version of the code so your building looks more like a castle.

![](bbox=[0.23, 0.38, 0.89, 0.65])

Figure 12-3: The description of the ghost castle is displayed.

**BONUS OBJECTIVE: A WARM WELCOME**

Wouldn't it be cool if the name of any building you walked into in the chat automatically? Well, it's possible, but it's a bit challenging. If you want to try this, you can use the showerpy program from Mission #32 (page 120) as a starting point. The file should be in your iStatements folder. You can use the program to detect the coordinates of the player and, if they're inside the building, call the building object's getInfo() method.