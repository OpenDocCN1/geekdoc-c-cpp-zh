# # Helping Hands: IntelliSense and Syntax Coloring

If you're following along and typing in Small Basic, you've seen how it analyzes what you type, even before you finish the word. Small Basic offers a list of suggestions that could help you complete what you're typing. You can scroll through this list by pressing the up and down arrows on your keyboard. Press enter or double-click your selection to insert the highlighted text into your code. This technology is called _intelligent sense_ or _IntelliSense_ for short. Use it to speed up your typing time and reduce your syntax errors.

You can make IntelliSense transparent by just holding down the CTRL key to see your code underneath it.

You might have also noticed that the Small Basic Editor used different colors for some words in the program. This feature is called _syntax coloring_. _Keywords_, which are reserved words with special meanings to Small Basic, are shown in blue-purple. _Strings_, which are sequences of characters enclosed in quotes, are orange, and so are numbers. Method names are dark red, object names are blue-green, and so on. Syntax coloring helps you distinguish the different parts of the code and makes your program easier to read. You'll learn more about these parts of code later in the book.

# ## TRY IT OUT 1-1

Type the following program into the Editor, and then run it to see what happens. The output of the program is shown in Figure 1-5.

```
GraphicsWindow.DrawEllipse(20, 20, 100, 100)
GraphicsWindow.DrawRectangle(140, 20, 100, 100)
GraphicsWindow.FillEllipse(260, 20, 200, 100)
```

The numbers illustrate how Small Basic followed your code.

![](bbox=[0.25, 0.65, 0.85, 0.8])

Figure 1-5: The output of the program