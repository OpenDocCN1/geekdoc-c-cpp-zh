```
public void windowClosing(WindowEvent e)
{
    exitButton.doClick();
}
}
```

| Listener Interface | Adapter Class |
|---|---|
| WindowListener | WindowAdapter |
| KeyListener | KeyAdapter |
| MouseListener | MouseAdapter |
| FocusListener | FocusAdapter |

That saves some code. You can save even more code by skipping the Closer class and handling the window closing event with an anonymous inner class instead. Then the statement in the frame constructor that registers the window event listener looks like this:

```
addWindowListener(new WindowAdapter()
{
    public void windowClosing(WindowEvent e)
    {
        exitButton.doClick();
    }
});
```

Here the window listener is created as an anonymous inner class that extends WindowAdapter and defines the windowClosing method.

> **TECHNICAL STUFF** An anonymous inner class is simply a class that has no name, is used only once in the program, and is defined right at the spot where it's used. For a rundown of the weird syntax used to create an anonymous inner class, refer to Book III, Chapter 7.

It would be nice if you could avoid the crazy anonymous class syntax and it a simple Lambda expression as you do to set up a simple button event listener. No such luck. Unfortunately, because the WindowAdapter interface defines more than one method, it does not qualify as a functional interface. Thus you can't use it in a Lambda expression.

# Revisiting the ClickMe Program

Now that you've mulled over the various techniques for creating an Exit button and handling the Close button, Listing 2-4 presents a third version of the ClickMe program that adds all these features so you can see how they