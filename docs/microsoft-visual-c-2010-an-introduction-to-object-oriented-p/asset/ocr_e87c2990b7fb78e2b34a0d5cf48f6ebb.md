Watch the video Handling Control Component Events.

have used the IDE to create these events just by selecting them from the Properties list and writing the action statements you want. The IDE saves you time by automatically entering the needed statement correctly. However, by knowing how to manually create a GUI program that contains events, you gain a greater understanding of how event handling works. This knowledge helps you troubleshoot problems and helps you create your own new events and handlers when necessary.

# Handling Control Component Events

+   1. The default methods generated when you double-click a Control in the IDE are known as procedures.
+   2. A Form can contain any number of Controls that might have events associated with them, and a single Control might be able to raise any number of events.
+   3. You can type any statements you want within an automatically generated event method.

The false statement is #1. The default methods generated when you double-click a Control in the IDE are known as event handlers.

# Handling Mouse and Keyboard Events

Users can interact with GUI applications in multiple ways. Certainly the most common tactics are to use a mouse or to type on a keyboard. Mouse and keyboard events are similar in that every mouse or key event-handling method must have two parameters: an object representing the sender and an object that holds information about the event.

# Handling Mouse Events

Mouse events include all the actions a user takes with a mouse, including clicking, pointing, and dragging. Mouse events can be handled for any Control through an object of the class MouseEventArgs. The delegate used to create mouse event handlers is MouseEventHandler. Depending on the event, the type of the second parameter in the event-handling method is EventArgs or