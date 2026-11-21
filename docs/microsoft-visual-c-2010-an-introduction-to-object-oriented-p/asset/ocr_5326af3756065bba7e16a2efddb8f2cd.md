![](bbox=[0.06, 0.07, 0.41, 0.24])

Figure 13-9 Output of the Greeting2 program

# Understanding Delegates

+   1. A delegate is an object that contains a reference to a method.
+   2. Once you have created a delegate, it can encapsulate any method with the same identifier as the delegate.
+   3. A composed delegate can be created using the += operator; it calls the delegates from which it is built.

The false statement is #2. Once you have created a delegate, it can encapsulate any method with the same return type and parameter list as the delegate.

# Declaring Your Own Events and Handlers and Using the Built-in EventHandler

To declare your own event, you use a delegate. An event provides a way for the clients of a class to dictate methods that should execute when an event occurs. The clients identify methods to execute by associating the delegate with the method that should execute when the event occurs. Just like the event handlers that are automatically created in the IDE, each of your own event handler delegates requires two arguments: the object where the event was initiated (the sender) and an EventArgs argument. You can create an EventArgs object that contains event information, or you can use the EventArgs class static field named Empty, which represents an event that contains no event data. In other words, using the EventArgs.Empty field simply tells the client that an event has occurred, without specifying details.