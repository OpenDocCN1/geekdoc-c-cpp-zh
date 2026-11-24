
diameter = diameter - 2 * RING_WIDTH
x = x + RING_WIDTH
y = y + RING_WIDTH

Finally, the parameters of the outer circle, which is drawn first, must be initialized before the first iteration of the loop. The diameter of the outer circle is equal to the size of the target. Its bounding box is offset from the window border by TARGET_OFFSET pixels in both the horizontal and vertical directions.

```
diameter = target_size
x = TARGET_OFFSET
y = TARGET_OFFSET
```

## Step 6 Draw the bull's eye in the center.

After drawing the black and white rings, we still have to draw the bull's eye in the center as a red filled circle. When the loop terminates, the circle parameters (position and diameter) will be set to the values needed to draw that circle.

## Step 7 Implement your solution in Python.

The complete program is provided below. Note that we use the setBackground canvas method to set the background color of the canvas to a light gray instead of the default white. (See Appendix D for a complete description of the graphics module.)

## ch04/bullseye.py

```
1 ##
2 # Draws a target with a bull's eye using the number of rings specified by the user.
3 #
4 #
5 from graphics import GraphicsWindow
6 #
7 # Define constant variables.
8 MIN_NUM_RINGS = 2
9 MAX_NUM_RINGS = 10
10 RING_WIDTH = 25
11 TARGET_OFFSET = 10
12 #
13 # Obtain number of rings in the target.
14 numRings = int(input("Enter # of rings in the target: "))
15 while numRings < MIN_NUM_RINGS or numRings > MAX_NUM_RINGS :
16 print("Error: the number of rings must be between",
17 "MIN_NUM_RINGS, "and", MAX_NUM_RINGS)
18 numRings = int(input("Re-enter # of rings in the target: "))
19 #
20 # Determine the diameter of the outermost circle. It has to be drawn first.
21 diameter = (numRings + 1) * RING_WIDTH * 2
22 #
23 # Determine the size of the window based on the size of the outer circle.
24 winSize = diameter + 2 * TARGET_OFFSET
25 #
26 # Create the graphics window and get the canvas.
27 win = GraphicsWindow(winSize, winSize)
28 canvas = win.canvas()
29 #
30 # Use a light gray background for the canvas.
31 canvas.setBackground("light gray")
32 #
33 # Draw the rings, alternating between black and white.
34 x = TARGET_OFFSET
35 y = TARGET_OFFSET
36 for ring in range(numRings) :
37     if ring % 2 == 0 :
38         canvas.setColor("black")
39     else :
40         canvas.setColor("white")
41         canvas.drawOval(x, y, diameter, diameter)
42     diameter = diameter - 2 * RING_WIDTH
43     x += RING_WIDTH
44     y += RING_WIDTH
46 # Draw the bull's eye in red.
48 canvas.setColor("red")
49 canvas.drawOval(x, y, diameter, diameter)
50 win.wait()
```

## Computing & Society 4.2 Software Piracy

![](img/750b92790cdabe8df976962ba8bc905d_223_0.png)

As you read this, you will have written a few computer programs and experienced firsthand how much effort it takes to write even the humblest of programs. Writing a real software product, such as a financial application or a computer game, takes a lot of time and money, few people, and few companies are generous enough to give their products away. If they don't have a reasonable chance to make more money from their effort. (Actually, some companies give away their software in the hope that users will upgrade to more elaborate paid versions. Other companies give away the software that enables users to read and use files but sell software that enables users to create those files. There are individuals who donate their time, out of enthusiasm, and produce programs that you can copy freely.)
When selling software, a company must rely on the honesty of its customers. It is an easy matter for an unscrupulous person to make copies of computer programs without paying for them. In most countries, such copying is illegal. Most governments provide legal protection, such as copyright laws and patents, to encourage the development of new products. Countries that tolerate widespread piracy have found that they have an ample cheap supply of foreign software, but no local manufacturers willing to design good software for their own citizens, such as word processors in the local script or financial programs adapted to the local tax laws.
When a mass market for software appeared, vendors were enraged by piracy; they lost through piracy. They tried to fight back by various schemes to ensure that only the legitimate owner could use the software, such as *dongles*—devices that must be attached to a printer port before the software will run. Legitimate users hated these measures. They paid for the software, but they had to suffer inconvenience, and they had as much trouble making multiple dongles sticking out from their computer. In the United States, market pressures forced most vendors to give up on these copy protection schemes, but they are still commonplace in other parts of the world.
Because it is so easy and inexpensive to pirate software, and you never get caught, it is easy to convince yourself that you are doing no harm. If a package that you would really like to have is too expensive for your budget, do you stay honest and get by with a more affordable product?
Of course, piracy is not limited to software. The same issues arise for other digital products as well. You may have had the opportunity to download copies of songs or movies without payment. Or you may have been frustrated by a copy protection device on your music player that made it difficult for you to listen to songs that you paid for. Admittedly, it can be difficult to have a lot of sympathy for a musician who lives in a mansion and earns a lot of money for what seems to have been very little effort on their part, at least when compared to the effort that goes into designing and implementing a software package. Nevertheless, it seems only fair that artists and authors receive some compensation for their efforts. How to pay artists, authors, and programmers fairly, without burdening honest customers, is an unsolved problem at the time of this writing, and many computer scientists are engaged in research in this area.

## Explain the flow of execution in a loop.

- A while loop executes instructions repeatedly while a condition is true.
- An off-by-one error is a common error when programming loops. Think through simple test cases to avoid this type of error.

![](img/750b92790cdabe8df976962ba8bc905d_224_0.png)

## Use the technique of hand-tracing to analyze the behavior of a program.

- Hand-tracing is a simulation of code execution in which you step through instructions and track the values of the variables.
- Hand-tracing can help you understand how an unfamiliar algorithm works.
- Hand-tracing can show errors in code or pseudocode.

![](img/750b92790cdabe8df976962ba8bc905d_224_1.png)

## Implement loops that read sequences of input data.

- A sentinel value denotes the end of a data set, but it is not part of the data.
- A pair of input operations, known as the priming and modification reads, can be used to read a sentinel-terminated sequence of values.
- Use input redirection to read input from a file. Use output redirection to capture program output in a file.

![](img/750b92790cdabe8df976962ba8bc905d_224_2.png)

## Use the technique of storyboarding for planning user interactions.

- A storyboard consists of annotated sketches for each step in an action sequence.
- Developing a storyboard helps you understand the inputs and outputs that are required for a program.

## Know the most common loop algorithms.

![](img/750b92790cdabe8df976962ba8bc905d_224_3.png)

- To compute an average, keep a total and a count of all values.
- To count values that fulfill a condition, check all values and increment a counter for each match.
- To find the largest value, update the largest value seen so far whenever you see a larger one.
- To compare adjacent inputs, store the preceding input in a variable.

## Use for loops for implementing count-controlled loops.

![](img/750b92790cdabe8df976962ba8bc905d_224_4.png)

- The for loop is used to iterate over the elements of a container.
