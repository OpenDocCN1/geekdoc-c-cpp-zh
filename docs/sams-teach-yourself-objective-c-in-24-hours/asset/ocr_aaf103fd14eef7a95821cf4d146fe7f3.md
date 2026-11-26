Q. What is one of the reasons why iOS actions can have both a sender and an event?

A. On OS X, user events for controls are primarily mouse clicks. With Cocoa Touch, a wider variety of taps and gestures can be used. The event argument lets you find out more about how an action was triggered.

# Workshop

# Quiz

+   1. How many actions should be connected to an interface element?
+   2. How do you choose a name for an action?

# Quiz Answers

+   1. At least one action should be connected to an interface element if it is enabled. Remember to differentiate enabled from disabled interface elements so that users don't wander around clicking on everything on the screen.
+   
+   2. Use the standard naming convention for methods that you have adopted for your project. Action names are not subject to additional constraints; it is the arguments that must adhere to specific names and types.

# Activities

Use the examples in this hour to build an interface with menus (OS X) or controls such as buttons (iOS). This is a good way to start exploring the Cocoa frameworks with the debugger and, if you want to, with interface elements such as text fields. They all use the same basic pattern: Create an object such as a button or menu command and Control-drag to the interface file. This hour showed you how to create actions. Just choose Outlet instead of Action in the small dialog and you will have created a property that you can use to modify the behavior and appearance of the interface element.