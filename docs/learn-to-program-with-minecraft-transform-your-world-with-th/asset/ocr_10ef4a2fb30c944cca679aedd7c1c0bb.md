Later you meet five more cats and decide you want to update this value. What happens if you change the value of cats to 10?

```
>>> cats = 10
>>> cats
10
```

When you ask Python for the new value of cats, it's no longer 5!
Now when you use the cats variable in a program, it will use the new
value of 10.

There are many types of data that you can store in variables. Data types
tell the computer how to work with a particular piece of data. I'll start
discussing one of the types you'll use most often: integers. Later in the
chapter, I'll also introduce the floats data type.

# INTEGERS

Integers are positive or negative whole numbers. Values such as 10, 32, -6,
194689, and -5 are integers, but 3.14 and 6.025 are not.

You probably use integers every day without even thinking about it,
even in Minecraft! For example, you might see 12 cows on a hillside while
you're on your way to mine 5 diamonds with 2 fresh apples in your inventory.
All those numbers are integers.

Let's say you have five pigs in your Minecraft world and you want to
write a program that uses the number of pigs in some way. In Python, you'd
declare an integer variable to represent the number of pigs:

```
>>> pigs = 5
```

You can also store negative values in variables. For example, to say the
temperature is negative five degrees, you would set a variable like so:

```
>>> temperature = -5
```

To use Python variables and integers with Minecraft, complete the first
mission.

# MISSION #1: TELEPORT THE PLAYER

In this mission, you'll explore how variables work by teleporting your player
to a new location using integers.

As shown in Figure 2-3, your player has a position in the Minecraft world
that is represented by three coordinates: x, y, and z. The letter y represents
height, and x and z represent horizontal positions on a flat plane.