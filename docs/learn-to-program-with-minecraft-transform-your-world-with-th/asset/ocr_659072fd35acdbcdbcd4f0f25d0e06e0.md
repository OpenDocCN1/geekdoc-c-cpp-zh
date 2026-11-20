# MISSION #53: SIGHTSEEING GUIDE

When you're using dictionaries, you can store any data type as the value, even lists and tuples. For example, you could store a tuple containing values for x, y, and z. Here's an example of code that does just that:

```
places = {'living room': (76, 1, -61), 'Bedroom': (61, 9, -61)}
```

The places dictionary stores two items. The dictionary key is the name of a location in my Minecraft game (such as my living room or bedroom), and the value is a tuple of the coordinates. If I wanted to access the coordinates of my living room, I would use the following code:

```
location = places['living room']
x, y, z = location[0], location[1], location[2]
```

Your mission is to create a program that uses a dictionary to store the locations of different places in your Minecraft game so you can teleport to them by name. Include as many locations in the dictionary as you want. To teleport to those locations, you need to access the tuple of coordinates stored in the dictionary and then set x, y, and z to the values stored in the tuple. Comments in the code show where to do this.

Copy Listing 9-7 into the IDLE text editor and save it in the lists folder as sightseeingGuide.py.

sightseeing Guide.py

```
from mcpi.minecraft import Minecraft
mc = Minecraft.create()

# Add locations to the dictionary
places = {}

choice = ""
while choice != "exit":
    choice = input("Enter a location ('exit' to close: ")
    if choice in places:
        # Store the dictionary item's value using its key (choice)
        location =
        # Store the values stored in the tuple in the x, y, and z variables
        x, y, z =
        mc.player.setTilePos(x, y, z)
```

Listing 9-7: Some neat code to teleport to different locations

I've included a statement that asks you to enter the name of the location you want to go to. This input is stored in the choice variable. The program then uses an if statement to check whether the value of choice is in the dictionary. The last line uses the x, y, and z variables to teleport the player to the position stored in the dictionary.

When the program runs, enter the name of the location that you want to go to. Figure 9-8 shows my version of the program teleporting me to different places in my game.