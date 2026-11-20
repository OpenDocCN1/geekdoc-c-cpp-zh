```
gift = mc.getBlock(x, y, z)
if gift == 0:
    # Add your code here
else:
    mc.postToChat("Place an offering on the pedestal.")
```

# Listing 6-5: The start of the code to open a secret door when you place a gift on a pedestal

Create a new file in IDLE and save it as secretDoor.py in the ifStatements folder. Change the coordinates in this program to match the location where your diamond block key will need to be placed in your Minecraft world. Copy Listing 6-5 and add code for these tasks:

+   - If a diamond block (57) is on the pedestal, open a secret passage to the secret room. (Hint: To create an opening in the building, try setting the blocks to air.)
+   - When a block that is not diamond is on the pedestal, make the floor under the player turn to lava (10).

You'll need to use a nested if statement to complete this program. Because this is a more complex program, you should build and test it in stages. When you've added a feature, run the program and make sure that part works before moving on. Debugging small code pieces is easier than fixing lengthy code pieces. Figure 6-5 shows the secret passage opening.

![](bbox=[0.23, 0.5, 0.9, 0.77])

# Figure 6-5: The secret passage to the temple is now open.

**BONUS OBJECTIVE: ESCALATOR**

What else could you make by changing the secretDoor.py program? Could you make an automatic door that detects when the player is next to it or an escalator that automatically moves the player up some stairs when they stand at the bottom?