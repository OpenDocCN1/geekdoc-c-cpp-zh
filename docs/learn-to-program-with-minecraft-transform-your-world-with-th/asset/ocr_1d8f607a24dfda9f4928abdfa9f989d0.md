You can combine the not operator with the in operator to produce the opposite effect. Instead of returning True when an item is in a list, the code will return False and vice versa. Here's how that looks (note that the bodies of the if and else statements have also been swapped):

```
>>> cake = ["Eggs", "Butter", "Sugar", "Milk", "Flour"]
>>> if "Ham" not in cake:
...     print("Good. Ham in a cake is a terrible mistake.")
>>> else:
...     print("That cake sounds disgusting")
```

You can use either technique in your programs. Just choose the one that you think makes the most sense!

# MISSION #52: NIGHT VISION SWORD

Do you forget to bring enough torches with you when you're exploring caves in Minecraft? I do that all the time. Sometimes I forget to bring any torches, and I'm too far into the cave to go back. So I fumble around in the dark, not really sure if I'm finding anything useful. But with your Python knowledge, you can make a program to help you find diamonds with your sword.

Let's write a basic program that uses the pollBlockHits() function to check whether any of the blocks you've hit are diamond ore. This is useful for exploring caves with no light or playing a game of “find the diamond ore” in the dark. The code is in Listing 9-6. Copy it into a new file and save it as nightVisionSword.py in the lists folder.

```
from mcpi.minecraft import Minecraft
mc = Minecraft.create()

import time

blocks = []

while True:
    hits = mc.events.pollBlockHits()
    if len(hits) > 0:
        hit = hits[0]
        x, y, z = hit.pos.x, hit.pos.y, hit.pos.z
        block = mc.getBlock(hit.x, hit.y, hit.z)
        blocks.append(block)

    # Add the if statement here

    time.sleep(0.2)
```

Listing 9-6: This program will help you find diamond ore in the dark.