![](bbox=[0.236, 0.066, 0.526, 0.163])

Figure 5-1: Hello, turtle!

You might wonder how useful this slow creature can be, but don't underestimate its powers. Once upon a time a turtle won a race against the fastest hare on Earth!

Small Basic's turtle uses the graphics window's pen to draw lines. He always carries this pen (perhaps it's hidden in his shell next to the turtle wax), and you can decide if the pen is up or down! When the pen is down, the turtle draws as it moves. When the pen is up, the turtle moves without leaving a trace. You can command the turtle to put down its pen or lift up its pen by using the PenDown() and PenUp() methods (see Figure 5-2).

![](bbox=[0.236, 0.38, 0.68, 0.48])

Figure 5-2: Illustrating the PenUp() and PenDown() methods

The default pen state is down, so the turtle's ready to draw from the day it's born. Now let's explore what it can do.

# Moving the Turtle

You can enter commands to tell your turtle what to do, just like Ash Ketchum commands Pikachu, you'll command your turtle. First, let's use the Turtle object to tell the turtle to move!

Give it a push by entering these lines in the Editor. Then click Run.

```
Turtle.Show()
Turtle.Move(100)
```

Go, turtle, go! The Move() method in this example commands the turtle to move forward 100 pixels.

Now let's look at the two different ways of moving your turtle: absolute motion and relative motion.