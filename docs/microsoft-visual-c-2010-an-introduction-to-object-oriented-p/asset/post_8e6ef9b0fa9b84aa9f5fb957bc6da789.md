
The class in Figure 13-10 contains fields that will hold an ID number and grade point average (GPA) for a Student. The first shaded statement in the figure defines a third Student class attribute—an event named Changed. The declaration for an event looks like a field, but instead of being an int or a double, it is a ChangedEventHandler.

The Student class event (Changed) looks like an ordinary field. However, you cannot assign values to the event as easily as you can to ordinary data fields. You can take only two actions on an event: You can compose a new delegate onto it using the += operator, and you can remove a delegate from it using the -= operator. For example, to add StudentChanged to the Changed event of a Student object named stu, you would write the following:

```
stu.Changed += new ChangedEventHandler(StudentChanged);
```

In the Student class, each set accessor assigns a value to the appropriate class instance field. However, when either the idNum or the gpa changes, the method in the Student class named OnChanged() is also called, using EventArgs.Empty as the argument. The OnChanged() method calls Changed() using two arguments: a reference to the Student object that was changed and the empty EventArgs object. Calling Changed() is also known as invoking the event.

Events usually are declared as public, but you can use any accessibility modifier.

If no client has wired a delegate to the event, the Changed field will be null, rather than referring to the delegate that should be called when the event is invoked. Therefore, programmers often check for null before invoking the event, as in the following example:

```
if(Changed != null) {
    Changed(this, e);
}
```

For simplicity, the example in Figure 13-10 does not bother checking for null.

Figure 13-11 shows an EventListener class that listens for Student events. This class contains a Student object that is assigned a value using the parameter to the EventListener class constructor. The StudentChanged() method is added to the Student's event delegate using the += operator. The StudentChanged() method is the event-handler method that executes in response to a Changed event; it displays a message and Student data.

```
class EventListener
{
    private Student stu;
    public EventListener(Student student)
    {
        stu = student;
        stu.Changed += new ChangedEventHandler
            (StudentChanged);
    }

    private void StudentChanged(object sender, EventArgs e)
    {
        Console.WriteLine("The student has changed.");
        Console.WriteLine(" ID# {0} GPA {1}",
            stu.IdNum, stu.Gpa);
    }
}
```

### Figure 13-11 The EventListener class

Figure 13-12 shows a program that demonstrates the Student and EventListener classes. The program contains a single Main() method, which declares one Student and registers the program to listen for events from the Student class. Then three assignments are made. Because this program is registered to listen for events from the Student, each change in a data field triggers an event. That is, each assignment not only changes the value of the data field, it also executes the StudentChanged() method that displays two lines of explanation. In Figure 13-13, the program output shows that an event occurs three times—once when the ID becomes 2345 (and the GPA is still 0), again when the ID becomes 4567 (and the GPA still has not changed), and a third time when the GPA becomes 3.2.

```
using System;
class DemoStudentEvent
{
    public static void Main()
    {
        Student oneStu = new Student();
        EventListener listener = new EventListener(oneStu);
        oneStu.IdNum = 2345;
        oneStu.IdNum = 4567;
        oneStu.Gpa = 3.2;
    }
}
```

### Figure 13-12 The DemoStudentEvent program

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_642_0.png)

### Figure 13-13 Output of the DemoStudentEvent program

## Using the Built-in EventHandler

The C# language allows you to create events using any delegate type. However, the .NET Framework provides guidelines you should follow if you are developing a class that others will use. These guidelines indicate that the delegate type for an event should take exactly two parameters: a parameter indicating the source of the event, and an EventArgs parameter that encapsulates any additional information about the event. For events that do not use additional information, the .NET Framework has already defined an appropriate delegate type named EventHandler.

Figure 13-14 shows all the code necessary to demonstrate an EventHandler. Note the following changes from the classes used in the DemoStudentEvent program:

- No delegate is declared explicitly in the Student class.
- In the first statement with shading in the Student class, the event is associated with the built-in delegate EventHandler.
- In the second statement with shading, which appears in the EventListener class, the delegate composition uses EventHandler.

```
using System;
class Student
{
    private int idNum;
    private double gpa;
    public event EventHandler Changed;
    public int IdNum
    {
        get
        {
            return idNum;
        }
    }
    set
    {
        idNum = value;
        OnChanged(EventArgs.Empty);
    }
}

public double Gpa
{
    get
    {
        return gpa;
    }
    set
    {
        gpa = value;
        OnChanged(EventArgs.Empty);
    }
}

private void OnChanged(EventArgs e)
{
    Changed(this, e);
}

class EventListener
{
    private Student stu;
    public EventListener(Student student)
    {
        stu = student;
        stu.Changed += new EventHandler(StudentChanged);
    }

    private void StudentChanged(object sender, EventArgs e)
    {
        Console.WriteLine("The student has changed.");
        Console.WriteLine("ID# {0} GPA {1}",
            stu.IdNum, stu.Gpa);
    }
}

class DemoStudentEvent2
{
    public static void Main()
    {
        Student oneStu = new Student();
        EventListener listener = new EventListener(oneStu);
        oneStu.IdNum = 2345;
        oneStu.IdNum = 4567;
        oneStu.Gpa = 3.2;
    }
}
```

### Figure 13-14 The Student, EventListener, and DemoStudentEvent2 classes

## Declaring Your Own Events and Handlers and Using the Built-in EventHandler

- 1. When an event occurs, any delegate that a client has given or passed to the event is invoked.
- 2. Built-in event handler delegates have two arguments, but those you create yourself have only one.
- 3. You can take only two actions on an event field: composing a new delegate onto the field using the += operator, and removing a delegate from the field using the -= operator.

The false statement is #2. Every event handler delegate requires two arguments—the object where the event was initiated (the sender) and an EventArgs argument.

## Handling Control Component Events

Handling events requires understanding several difficult concepts. Fortunately, you most frequently will want to handle events in GUI environments when the user will manipulate Controls, and the good news is that these events have already been defined for you. When you want to handle events generated by GUI Controls, you use the same techniques as when you handle events that are not generated by Controls. The major difference is that when you create your own classes, like Student, you must define both the data fields and events you want to manage. However, existing Control components, like Buttons and ListBoxes, already contain fields and public properties, like Text, as well as events with names, like Click. Table 13-1 lists just some of the more commonly used Control events.

You can consult the Visual Studio Help feature to discover additional Control events as well as more specific events assigned to individual Control child classes.

| Event | Description |
| :--- | :--- |
| BackColorChanged | Occurs when the value of the BackColor property has changed |
| Click | Occurs when a control is clicked |
| ControlAdded | Occurs when a new control is added |
| ControlRemoved | Occurs when a control is removed |
| CursorChanged | Occurs when the Cursor property value has changed |
| DragDrop | Occurs when a drag-and-drop operation is completed |
| DragEnter | Occurs when an object is dragged into a control's bounds |
| DragLeave | Occurs when an object has been dragged into and out of a control's bounds |
| DragOver | Occurs when an object has been dragged over a control's bounds |
| EnabledChanged | Occurs when the Enabled property value has changed |
| Enter | Occurs when a control is entered |
| FontChanged | Occurs when the Font property value has changed |
| ForeColorChanged | Occurs when the ForeColor property value has changed |
| GotFocus | Occurs when a control receives focus |
| HelpRequested | Occurs when a user requests help for a control |
| KeyDown | Occurs when a key is pressed while a control has focus; event is followed immediately by KeyPress |
| KeyPress | Occurs when a key is pressed while a control has focus; event occurs just after KeyDown |
| KeyUp | Occurs when a key is released while a control has focus |
| Leave | Occurs when a control is left |
| LocationChanged | Occurs when the Location property value has changed |
| LostFocus | Occurs when a control loses focus |
| MouseDown | Occurs when the mouse pointer hovers over a control and a mouse button is pressed |
| MouseEnter | Occurs when the mouse pointer enters a control |
| MouseHover | Occurs when the mouse pointer hovers over a control |
| MouseLeave | Occurs when the mouse pointer leaves a control |
| MouseMove | Occurs when the mouse pointer moves over a control |
| MouseUp | Occurs when the mouse pointer hovers over a control and a mouse button is released |
| MouseWheel | Occurs when the mouse wheel moves while a control has focus |
| Move | Occurs when a control is moved |
| Resize | Occurs when a control is resized |
| TextChanged | Occurs when the Text property value has changed |
| VisibleChanged | Occurs when the Visible property value has changed |
