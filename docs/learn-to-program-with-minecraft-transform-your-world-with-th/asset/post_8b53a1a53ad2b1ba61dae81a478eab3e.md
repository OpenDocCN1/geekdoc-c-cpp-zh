
The order of the if and elif statements is very important. If you put them in the wrong order, some of the code may never be reached, and your program will not run as expected.

For example, if we swap the if statement's condition with the first elif statement's condition, we run into a problem:

```python
zombies = int(input("Enter the number of zombies: "))
if zombies > 10:
    print("There's just half a Minecraft zombie apocalypse.")
elif zombies > 20:
    print("Ahhhh! Zombies!")
elif zombies == 0:
    print("No zombies here! Phew!")
else:
    print("Oh, you know, you zombies aren't so bad.")
```

Why is this wrong? Let's look at what happens when zombies is, say, 22. Because 22 is greater than 10, the first if statement's condition, zombies > 10, is true, and the if statement's code runs. Once this happens, none of the other elif and else statements will run. The program never reaches elif zombies > 20 because it already ran the body of the if statement. This is a bug.

If you ever get unexpected results from your if statements, always double-check that your if and elif statements are in the correct order.

## MISSION #29: TELEPORT TO THE RIGHT PLACE

When if and elif statements are in the wrong order, code you expect to run will not run, and code you don't expect to run will run. This can cause weird bugs in your programs. To fix the program, you need to put the conditions in the right order. Let's give this a try.

Listing 6-3 won't work. It's supposed to teleport the player to different locations depending on how many points the user enters. The points match up to the correct locations, but it looks like the conditions are not in the right order.

The more points a player has, the better the location. Here's the code. The conditions are set using setPos() for each location transport.

```python
from mcpi.minecraft import Minecraft
mc = Minecraft.create()

points = int(input("Enter your points: "))
if points > 2:
    mc.player.setPos(112, 10, 112)
elif points < 2:
    mc.player.setPos(0, 12, 20)
elif points > 4:
    mc.player.setPos(60, 20, 32)
elif points > 6:
    mc.player.setPos(32, 18, -38)
else:
    mc.postToChat("I don't know what to do with that information.")
```

### Listing 6-3: Depending on your points, you will teleport to a different location.

There's a separate condition for greater than 6 points, greater than 4 points, greater than 2 points, and then 2 or fewer points.

The last line, inside the else statement, won't run unless the user inputs something totally weird, like a string of text instead of their points, or enters nothing at all.

Create a new file in IDLE and save it as teleportScore.py in the ifStatements folder. Change the program so the conditions are in the correct order and all the locations can be reached. Test the program with different numbers of points to make sure the code for each teleport destination can run. Figure 6-4 shows the program not working.

![](img/2b5b059d88b6dd261650731fcdce517a_136_0.png)

### Figure 6-4: I didn't expect to end up here!

Because the program doesn't work at the moment, when I enter 5, it teleports me to the location for more than 2 points, even though I should go to the location for more than 4 points.

### BONUS OBJECTIVE: BEAM ME UP, SCOTTY

Create a program that allows you to input a location you want to teleport to as a string, such as “castle”. Use if statements and elif statements to choose which location you want to teleport to. For example, “sea fattest” will teleport you to one location and “tree house” will teleport you to another.

## NESTED IF STATEMENTS

Say you have an if statement, and if its condition is True, you want to test another condition (and run some code if this second condition is True). For example, if you're trying to make the entrance to your home base extra secret, you might write some code that checks whether you're standing on a switch. If that's true, another line of code checks whether you're holding the secret item that will unlock the door. How would you do that?

You can put one if statement inside the body of another if statement.

This is known as a nested if statement.

Listing 6-4 is an example of a nested if statement. A simple cash machine checks whether you have enough money and then asks you to confirm your withdrawal if you do. If you confirm, the program performs the withdrawal.

```python
withdrawal = int(input("How much do you want to withdraw?"))
balance = 1000

if balance >= withdrawal:
    confirm = input("Are you sure? ")
    if confirm == "Yes":
        print("Here is your money.")
else:
    print("Sorry, you don't have enough money.")
```

### Listing 6-4: An imaginary cash machine written with Python

Notice that the second if statement is indented inside the first if statement. If the outer if statement's condition 1 is True, you have enough money in your account, and the line confirm = input("Are you sure? ") runs. Then, if the inner if statement's condition 2 is True, the code prints "Here is your money."

## MISSION #30: OPEN A SECRET PASSAGE

In this mission, you'll expand on the previous example a bit. You'll create a building with a secret passage that opens only when a diamond block is placed on a pedestal. When any other type of block is placed on the pedestal, the floor will turn to lava!

First, build a building. To do this quickly, find the building.py program (page 56) in the math folder and run it. Don't add a door to the building. Outside, where you want to code the entrance to the building, place a single block to represent the pedestal. When you place a diamond block on top of the pedestal, the code will open a secret entrance in the side of the building. Listing 6-5 provides some skeleton code that you can use to get started.

```python
from mcpi.minecraft import Minecraft
mc = Minecraft.create()

x = 10
y = 11
z = 12

gift = mc.getBlock(x, y, z)
if gift == 0:
    # Add your code here
else:
    mc.postToChat("Place an offering on the pedestal.")
```

### Listing 6-5: The start of the code to open a secret door when you place a gift on a pedestal

Create a new file in IDLE and save it as secretDoor.py in the ifStatements folder. Change the coordinates in this program to match the location where your diamond block key will need to be placed in your Minecraft world. Copy Listing 6-5 and add code for these tasks:

- If a diamond block (57) is on the pedestal, open a secret passage to the secret room. (Hint: To create an opening in the building, try setting the blocks to air.)
- When a block that is not diamond is on the pedestal, make the floor under the player turn to lava (10).

You'll need to use a nested if statement to complete this program. Because this is a more complex program, you should build and test it in stages. When you've added a feature, run the program and make sure that part works before moving on. Debugging small code pieces is easier than fixing lengthy code pieces. Figure 6-5 shows the secret passage opening.

![](img/2b5b059d88b6dd261650731fcdce517a_138_0.png)

### Figure 6-5: The secret passage to the temple is now open.

### BONUS OBJECTIVE: ESCALATOR

What else could you make by changing the secretDoor.py program? Could you make an automatic door that detects when the player is next to it or an escalator that automatically moves the player up some stairs when they stand at the bottom?

## USING IF STATEMENTS TO TEST A RANGE OF VALUES

As you learned in Chapter 5, you can determine whether one value is between two other values in Python. Because a range check evaluates to True or False, you can use a range check as the condition in an if statement, just like you’d use a simple less-than/greater-than or equal to/not equal to comparison. Any expression that evaluates to True or False can be a condition of an if statement.

Say you’ve spent all day gathering ingredients to bake some delicious Minecraft cakes. You find enough ingredients to bake 30 cakes, and now you want to sell the cakes. The person buying cakes from you must buy 1 cake but less than 30; otherwise, you won’t sell cakes to that person. They can’t hog all the cakes!

This code represents the cake situation:

```python
cakes = int(input("Enter the number of cakes to buy: "))
if 0 < cakes < 30:
    print("Here are your " + str(cakes) + " cakes.")
elif cakes == 0:
    print("Don’t you want some delicious cake?")
else:
    print("That’s too many cakes! Don’t be selfish!")
```

If the cakes variable has a value between 0 and 30, such as 15, we print “Here are your 15 cakes.” Otherwise, we print a different message. If cakes has a value of 0, we print “Don’t you want some delicious cake?” And if it’s greater than 30, we print “That’s too many cakes! Don’t be selfish!”

We can test a more complicated expression by adding a Boolean operator. If I was really weird and didn’t want people to buy a quantity of bread between 20 and 30, I could do this using the not operator:

```python
bread = int(input("Enter the amount of bread: "))
if not 20 <= bread <= 30:
    print("Here are your " + bread + " breads.")
else:
    print("I don’t sell that amount of bread for some reason.")
```

Here I use not operator and the greater than or equal to comparisons to test a range of values as the first condition. The range check determines whether the amount of bread people want to buy is between 20 and 30. Then, the not flips a True to a False and a False to True. So if bread is in the range, the overall expression evaluates to False, and we run the code in the else statement. If bread is not in range between 20 and 30—say it’s 40—the overall expression is True, and we print “Here are your 40 breads.”

If someone tries to buy 23 breads, I won’t let them. But 17 or 92 is just fine.
