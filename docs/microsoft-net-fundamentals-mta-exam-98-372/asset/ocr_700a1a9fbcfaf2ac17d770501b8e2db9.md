**CERTIFICATION READY**
How does event handling work in the .NET Framework?
1.2

An event enables an object to notify other objects or classes when something of interest occurs. Event-driven programming is a popular way to create user-interface based applications (such as Windows and Web applications) where you write methods that respond to events raised by controls such as buttons and list controls.

# Creating Delegates

A delegate is a special type that can hold a reference to a method. Delegates are commonly used to provide event-handling functionality.

A delegate is a reference type, but unlike other reference types, it holds a reference to a method rather than an object. You create a delegate with the delegate keyword, followed by a return type, the name of the new delegate, and the signature of the method that the delegate can reference to, as follows:

```
public delegate void MyDelegate (string param1, string param2);
```

This declaration defines a delegate named MyDelegate, which can hold reference to any method that returns nothing and accepts two string parameters, such as the following method:

```
void Method1 (string param1, string param2)
{
    return;
}
```

The delegate type can be used to declare a variable that can refer to a method with the same signature as the delegate. For example, you can say:

```
MyDelegate handler;
handler += Method1;
```

At this point, the handler variable is a delegate with a reference to the Method1. Notice that the syntax uses the addition assignment operation. It means that you can associate more than one method (of compatible signature) with the delegate object, creating an invocation list of one or more methods.

You can indirectly call the Method1 in this example by using the handler delegate:

```
handler("string1", "string2");
```

When the delegate is called like this, it invokes all the methods in its invocation list. In this specific example, the handler object refers to only one method (Method1) and, therefore, Method1 will be invoked with the two string objects as parameters.

Among many other applications, the delegates form the basis for event declarations, as discussed in the next section.