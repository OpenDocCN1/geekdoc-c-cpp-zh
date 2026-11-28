# Python Graphics

While dealing with text on the screen, either as a game or in a program, is great, there will come a time when a bit of graphical representation wouldn’t go amiss. Python 3 has numerous ways in which to include graphics and they’re surprisingly powerful too.

# GOING GRAPHICAL

You can draw simple graphics, lines, squares and so on, or you can use one of the many Python modules available, to bring out some spectacular effects.

# STEP 1

One of the best graphical modules to begin learning Python graphics is Turtle. The Turtle module is, as the name suggests, based on the turtle robots used in many schools, that can be programmed to draw something on a large piece of paper on the floor. The Turtle module can be imported with: `import turtle`.

![](bbox=[0.065, 0.455, 0.495, 0.645])

# STEP 3

The command `turtle.circle(50)` is what draws the circle on the screen, with 50 being the size. You can play around with the sizes if you like, going up to 100, 150 and beyond; you can draw an arc by entering: `turtle.circle(50, 180)`, where the size is 50, but you’re telling Python to only draw 180° of the circle.

![](bbox=[0.505, 0.455, 0.935, 0.645])

# STEP 2

Let’s begin by drawing a simple circle. Start a New File, then enter the following code:

```
import turtle
turtle.circle(50)
turtle.getscreen()._root.mainloop()
```

As usual press F5 to save the code and execute it. A new window will now open up and the ‘Turtle’ will draw a circle.

![](bbox=[0.065, 0.785, 0.495, 0.945])

# STEP 4

The last part of the circle code tells Python to keep remain open, so the user can click to close it. Now, let’s make a square:

```
import turtle
print("Drawing a square...")
for t in range(4):
    turtle.forward(100)
    turtle.left(90)
turtle.getscreen()._root.mainloop()
```

You can see that we’ve inserted a loop to draw the sides of the square.

![](bbox=[0.505, 0.835, 0.935, 0.945])