# USING THE BUILT-IN EventHandler

The C# language allows you to create events using any delegate type. However, the .NET Framework provides guidelines you should follow if you are developing a class that others will use. These guidelines indicate that the delegate type for an event should take exactly two parameters: a parameter indicating the source of the event, and an EventArgs parameter that encapsulates any additional information about the event. For events that do not use additional information, the .NET Framework has already defined an appropriate delegate type named EventHandler.

Figure 12-14 shows all the code necessary to demonstrate an EventHandler. Note the following changes from the classes used in the DemoStudentEvent program:

+   - No delegate named ChangedEventHandler is declared.
+   - In the first statement with shading in the Student class, the event is associated with the built-in delegate EventHandler.
+   - In the second statement with shading, which appears in the EventListener class, the delegate composition uses EventHandler.

```
using System;
public class Student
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
    }
}
```

Figure 12-14 The Student, EventListener, and DemoStudentEvent2 classes (continued)