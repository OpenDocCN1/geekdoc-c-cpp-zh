```
1 ' MoveTo.sb
2 Turtle.Show()
3 Program.Delay(1000)
4 Turtle.MoveTo(100, 140)
```

# Listing 5-2: Moving the turtle using absolute motion

You can see the output of this program in Figure 5-4. Again, the turtle starts at (320, 240) pointing north (line 2), and the program sleeps for 1 second so you can watch the turtle in action (line 3). After 1 second, the turtle turns toward (100, 140) before it starts its slow journey toward that point. This time, the turtle draws a line while moving (because the turtle’s pen is down by default). If you add Turtle.PenUp() anywhere before calling MoveTo(), the turtle moves to (100, 140) without leaving any trace.

![](bbox=[0.26, 0.34, 0.67, 0.58])

Figure 5-4: Using MoveTo() to set the turtle's absolute position

Note that when it stops moving, the turtle stays pointed in the direction it turned to originally. It doesn’t reset to face north again. Compare this figure to Figure 5-3, where the turtle remains pointing north, like it’s been picked up and moved to the new position.

Let’s say you want your turtle to face north after it completes its journey. Add the following statement at the end of Listing 5-2:

```
Turtle.Angle = 0
```

When the turtle reaches point (100, 140), it’ll turn in place to point north. Try it out! See Figure 5-5 to understand the relationship between the Angle property and the direction in which the turtle’s facing.