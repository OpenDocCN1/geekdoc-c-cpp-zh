+   - GUIs are event driven.
+   - When the user interacts with a GUI component, the interaction—known as an event—drives the program to perform a task. Common events include clicking a button, typing in a TextBox, selecting an item from a menu, closing a window and moving the mouse.
+   - A method that performs a task in response to an event is called an event handler, and the overall process of responding to events is known as event handling.

# Section 14.3.1 A Simple Event-Driven GUI

+   - An event handler executes only when the user performs the specific event.
+   - Each event handler receives two parameters when it’s called. The first—an object reference typically named sender—is a reference to the object that generated the event. The second is a reference to an event arguments object of type EventArgs (or one of its derived classes), which is typically named e. This object contains additional information about the event that occurred.
+   - EventArgs is the base class of all classes that represent event information.

# Section 14.3.2 Auto-Generated GUI Code

+   - Visual Studio generates the code that creates and initializes the GUI that you build in the GUI design window. This auto-generated code is placed in the Designer.cs file of the Form.
+   - The auto-generated code that defines the GUI is part of the Form’s class. The use of the partial modifier in the class declaration allows the class to be split among multiple files.
+   - The Designer.cs file declares the controls you create in Design mode.
+   - The Designer.cs file includes the Dispose method for releasing resources and method InitializeComponent, which sets the properties of the Form and its controls.
+   - Visual Studio uses the code in InitializeComponent to create the GUI you see in design view. Changing the code in this method may prevent Visual Studio from displaying the GUI properly.

# Section 14.3.3 Delegates and the Event-Handling Mechanism

+   - The control that generates an event is known as the event sender.
+   - An event-handling method—known as the event handler—responds to a particular event that a control generates.
+   - When an event occurs, the event sender calls its event handler to perform a task.
+   - The .NET event-handling mechanism allows you to choose your own names for event-handling methods. However, each event-handling method must declare the proper parameters to receive information about the event that it handles.
+   - Event handlers are connected to control’s events via special objects called delegates.
+   - A delegate object holds a reference to a method with a signature specified by the delegate type’s declaration.
+   - GUI controls have predefined delegates that correspond to every event they can generate.
+   - Since each event handler is declared as a delegate, the event sender can simply call the appropriate delegate when an event occurs. The delegate’s job is to invoke the appropriate method.
+   - Event delegates represent a set of delegate objects that all have the same signature.
+   - When an event occurs, its sender calls every method referenced by a multicast delegate. Multicast delegates enable several methods to be called in response to a single event.
+   - Event delegates derive from class MulticastDelegate, which derives from class Delegate (both from namespace System).