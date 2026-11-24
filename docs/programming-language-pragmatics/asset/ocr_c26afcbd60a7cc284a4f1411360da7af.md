# EXAMPLE 9.53
An event handler in Java

Other languages and systems are similar. In JavaFX, an event handler is typically an instance of a class that implements the EventHandler<ActionEvent> interface, with a method named handle:

```
class PauseListener implements EventHandler<ActionEvent> {
    public void handle(ActionEvent e) {
        // do whatever needs doing
    }
}
...
Button pauseButton = new Button();
pauseButton.setText("pause");
pauseButton.setOnAction(new PauseListener());
```

# EXAMPLE 9.54
An anonymous inner class handler

Written in this form, the syntax is more cumbersome than it was in C#. We can simplify it some using an anonymous inner class:

```
pauseButton.setOnAction(new EventHandler<ActionEvent>() {
    public void handle(ActionEvent e) {
        // do whatever needs doing
    }
});
```

Here the definition of our PauseListener class is embedded, without the name, in a call to new, which is embedded in the argument list of setOnAction. Like an anonymous delegate in C#, an anonymous class in Java can have only a single instance.

We can simplify the syntax even further by using a Java 8 lambda expression:

# EXAMPLE 9.55
Handling an event with a lambda expression

```
pauseButton.setOnAction(e -> {
    // do whatever needs doing
});
```

This example leverages the functional interface convention of Java lambda expressions, described in Example 3.41. Using this convention, we have effectively matched the brevity of C#.

The action performed by a handler needs to be simple and brief, so the handler thread can call back into the kernel for another event. If the handler takes too long, the user is likely to find the application nonresponsive. If an event needs to initiate something that is computationally demanding, or that may need to perform additional I/O, the handler may create a new thread to do the work; alternatively, it may pass a request to some existing worker thread.