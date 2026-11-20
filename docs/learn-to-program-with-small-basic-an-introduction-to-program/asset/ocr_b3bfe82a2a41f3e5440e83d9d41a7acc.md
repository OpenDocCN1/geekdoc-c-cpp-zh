```
8 TextWindow.Write(N) ' Writes the number
9 TextWindow.CursorLeft = 14 ' Moves to next column
10 TextWindow.WriteLine(N * N) ' Writes its square
11 EndFor
```

# Listing 13-3: Using a For loop to build a list

Lines 3–4 write the headers for the two table columns. The loop at line 6 writes the five numbers and their squares. The TextWindow.CursorLeft property sets the desired position under each column (lines 7 and 9). Each time the code loops, it displays the correct value in its proper spot.

> **TRY IT OUT 13-4**
> 
> The famous song Twelve Days of Christmas goes like this: “On the first day of Christmas my true love gave to me a partridge in a pear tree. On the second day of Christmas my true love gave to me two turtle doves and a partridge in a pear tree. On the third day of...” and so on for 12 days. On the twelfth day, the singer received 12 + 11 + ... + 2 + 1 gifts. Write a program that shows the total gifts received on each of the 12 days. Include two columns in your output: the day number and the total gifts received on that day.

# Draw All Kinds of Lines

You can use For loops to change all kinds of values, including visual displays. Listing 13-4 draws 10 lines of increasing width in the graphics window.

```
1 ' Lines.sb
2 GraphicsWindow.Title = "Lines"
3 GraphicsWindow.PenColor = "Blue"
4 For N = 1 To 10
5 GraphicsWindow.PenWidth = N
6 y = N * 15 ' Vertical position of the line
7 GraphicsWindow.DrawLine(0, y, 200, y)
8 EndFor
```

# Listing 13-4: Increasing the line width with each iteration

After setting the window's title and the pen's color (lines 2–3), the program starts a For loop with a loop counter named N that uses the values from 1 to 10 (line 4). In each iteration, the program sets the pen's width to the current value of N (line 5), sets the vertical position of the line (line 6), and then draws a line that is 200 pixels long (line 7). The output is shown in Figure 13-4.

![](bbox=[0.7, 0.73, 0.9, 0.88])

Figure 13-4: The output of the Lines.sb program