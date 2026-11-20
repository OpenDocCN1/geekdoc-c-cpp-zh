For example, to make the TextWindow object output yellow text, you would type:

```
TextWindow.ForegroundColor = "Yellow"
```

That statement changes the TextWindow object's state: after this statement, any text printed by calling WriteLine() is displayed in yellow. But any text that has already been displayed in the text window won't be affected. The statement tells the TextWindow object, “From this point on display text using a yellow color.”

# Working with Properties

Listing 2-6 shows some ways you can put the TextWindow properties to use:

```
1 ' Properties.sb
2 TextWindow.Title = "Discovering Properties..."
3 TextWindow.BackgroundColor = "Yellow"
4 TextWindow.Clear()
5
6 TextWindow.CursorLeft = 4
7 TextWindow.CursorTop = 1
8 TextWindow.ForegroundColor = "Blue"
9 TextWindow.Write("BLUE TEXT")
10
11 TextWindow.CursorTop = 3
12 TextWindow.ForegroundColor = "Red"
13 TextWindow.Write("RED TEXT")
14
15 TextWindow.CursorLeft = 1
16 TextWindow.CursorTop = 5
17 TextWindow.BackgroundColor = "Green"
```

Listing 2-6: Place and color your text

Running this code gives you the output in Figure 2-6.

![](bbox=[0.23, 0.67, 0.55, 0.75])

Figure 2-6: The output of the program in Listing 2-6.

Now let's walk through the code. Figure 2-7 will help you visualize what's happening. It illustrates the text window as a rectangular grid of characters and shows the position of the cursor after Small Basic completes each statement.