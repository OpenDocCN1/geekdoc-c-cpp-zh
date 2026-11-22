To start the program, enter:

```
jupyter qtconsole
```

If the console doesn't appear automatically, check your task bar. Later, if you want to update the app, enter the following:

```
conda update qtconsole
```

> **NOTE** If you have both Navigator and Anaconda Prompt (or the Terminal) open at the same time, and are working between them, you'll need to click the Refresh button on the Navigator Home screen after using `conda` to install or remove packages. This will update the Install and Launch buttons on the Navigator app tiles to the correct state.

# The Qt Console Controls

The Qt console is *interactive*, which means that it behaves like an electronic calculator. Any instructions you enter will be run immediately. In fact, you can use the console as a calculator:

```
In [1]: 5 * 2 + (10 / 2)
Out[1]: 15.0
```

Notice how the console marks input versus output and includes line numbers. Although you can't see it in a black and white book, the Qt console also uses different colors to distinguish among keywords, comments, error messages, and so on. Called *syntax highlighting*, this color-coding helps you to visually categorize your code.

You can also choose a light or dark background. Indeed, this would be a good time to play with some of the screen configuration choices to see which one you like best.

# Choosing a Syntax Style

At the top of the Jupyter Qt console window, click **View ▶ Syntax Style**. You'll see a list of around 36 style types, including the popular `emacs`, `vim`, and `vs` styles. Choose one and then enter the code you see in Figure 3-4, which will let you see some of the theme's color choices. This book uses the default syntax style unless noted otherwise.

To compare styles, open new tabs using **File ▶ New Tab with New kernel**. Then use **Window ▶ Rename Current Tab** to name the tab for the style currently on display (such as “Monokai” in Figure 3-4). You can copy the code from one tab to the next to see the highlighting changes.