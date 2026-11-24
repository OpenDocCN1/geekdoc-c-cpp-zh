# Defining a Delegate

![](bbox=[0.203, 0.153, 0.869, 0.513])

# Key Points

A delegate is a reference to one or more methods, so when you define a delegate, you must specify the signature of the delegate. Methods that the delegate refers to must have matching signatures. You define a delegate by using the **delegate** keyword. When you define a delegate, you create a new type; this is the same as using the **class** or **struct** keywords. You can specify an access modifier for a delegate in the same way as you can for any type.

> **Note.** When you use the **delegate** keyword to define a new delegate type, the Visual C# compiler converts the new delegate type to inherit from the **MulticastDelegate** class. You cannot explicitly inherit from the **MulticastDelegate** class—you must use the **delegate** keyword.

The following code example shows a simple delegate.

```
public delegate bool isValidDelegate();
```