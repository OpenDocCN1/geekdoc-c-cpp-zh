```
@selector (alloc)
```

The following expression produces a selector for the `setTo:over:` method that you implemented in your `Fraction` class. (Remember those colon characters in the method names.)

```
@selector (setTo:over:)
```

To see whether an instance of the `Fraction` class responds to the `setTo:over:` method, you can test the return value from the expression, like this:

Click here to view code image

```
[Fraction instancesRespondToSelector: @selector (setTo:over:)]
```

Remember, the test covers inherited methods, not just one that is directly defined in the class definition.

The `performSelector:` method and its variants (not shown in Table 9.1) enable you to send a message to an object, where the message can be a selector stored inside a variable. For example, consider this code sequence:

Click here to view code image

```
SEL     action;
id      graphicObject;
...
action = @selector (draw);
...
[graphicObject performSelector: action];
```

In this example, the method indicated by the `SEL` variable `action` is sent to whatever graphical object is stored in `graphicObject`. Presumably, the action might vary during program execution—perhaps based on the user’s input—even though we’ve shown the action as `draw`. To first ensure that the object can respond to the action, you might want to use something like this:

Click here to view code image

```
if ([graphicObject respondsToSelector: action] == YES)
    [graphicObject performSelector: action]
else
    // error handling code here
```

# Note

The `respondsToSelector:` method is used extensively in iOS for implementing the concept of *delegation*. As you’ll learn in Chapter 10, “More on Variables and Data Types,” the system often gives you the option to implement one or more methods in your class to handle certain events or provide certain information (such as the number of sections in a table). For the system to determine whether you have in fact implemented a particular method, it uses `respondsToSelector:` to see whether it can delegate the handling of the event to your method. If you didn’t implement the method, it takes care of the event itself, doing whatever is defined as the default behavior.

You can employ other strategies as well: You can forward the message to another object to handle using the `forwardInvocation:` method, but covering how to do this is beyond the scope of this