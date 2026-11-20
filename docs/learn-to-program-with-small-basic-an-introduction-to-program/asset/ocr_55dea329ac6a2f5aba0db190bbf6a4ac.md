But matrices aren't only about numbers. You can use them to make some fun, colorful applications too. In the next example, you'll create a colorful grid and animate it.

# # Animated Squares

In this example, you'll write a program that creates a 4'8 grid of randomly colored squares and then animates these squares to fly up to the upper-left corner of the GraphicsWindow, as shown in Figure 17-4.

![](bbox=[0.24, 0.23, 0.9, 0.37])

Figure 17-4: Illustrating the output of the AnimatedSquares.sb program

The complete application is shown in Listing 17-2.

```
1 ' AnimatedSquares.sb
2 ' Creates a 4x8 grid of randomly colored squares
3 For r = 1 To 4 ' 4 rows
4 For c = 1 To 8 ' 8 columns
5 clr = GraphicsWindow.GetRandomColor()
6 GraphicsWindow.BrushColor = clr
7 box[r][c] = Shapes.AddRectangle(20, 20) ' Adds a square
8 Shapes.Move(box[r][c], c * 20, r * 20) ' Positions it
9 EndFor
10 EndFor
11
12 ' Animates the squares to the upper left corner of the window
13 For r = 1 To 4
14 For c = 1 To 8
15 Shapes.Animate(box[r][c], 0, 0, 1000)
16 Program.Delay(400) ' A small delay (msec)
17 EndFor
18 EndFor
```

# Listing 17-2: Using a matrix to store shape IDs

The program uses nested For loop to create the squares (lines 3–10). The outer loop (which creates the rows) runs four times, and the inner loop (which creates the columns) runs eight times (lines 3–4) for a total of 32 iterations (4 * 8). In each pass of the inner loop, the square's color is set by changing the BrushColor property (lines 5–6), and a square is created by calling AddRectangle(). We save its identifier in box[r][c] (line 7), and then move the created square to its position on the square grid (see Figure 17-4). Let's take a closer look at lines 7–8.