Once again, without writing code, you have wired up an interface element to an action. In this case, it is a button rather than a menu command, but the process is the same.

# Comparing Actions in OS X and iOS

As you have seen, actions are a specific type of method that are used primarily to implement the consequence of a user's interaction with the user interface—often choosing a menu command or clicking a button or other interface control. Although you are free to name your action what you want, the format of its header is precise, which is one of the reasons it is easy to build the graphical user interface of Interface Builder.

GO TO ▶ Hour 12, “Routing Messages with Selectors,” p. 165, to learn more about how actions are dispatched.

The header for an action looks like this in both OS X and iOS:

```
- (IBAction)experimentButton:(id)sender;
```

As you see in the debugger at the bottom of Figure 11.11, although sender is typed as id (a generic object), when it is passed into the action, the actual type of the object is available (a UIButton in this case). This is the standard behavior.

# TIP

An id can be of any type, but at runtime its actual type is available to you.

As noted previously, IBAction is used by Interface Builder to help you build the interface. It signifies an action that can be connected to a control. The compiler defines IBAction as void, so by compile time this looks like a standard method.

In iOS, there are two variants on action signatures in addition to the one shown previously. You need not pass in a sender, but you can also pass in both a sender and an event as in the following methods:

```
- (IBAction)experimentButton2:(id)sender forEvent:(UIEvent *)event;
- (IBAction)experimentButton3;
```

You choose the type of action you want to create from the small dialog box in which you also name the action. Figure 11.12 provides a close-up view of this dialog box if you follow the previous steps to create a second button and a new action called experimentButton2. In this example, both the sender and event are chosen.