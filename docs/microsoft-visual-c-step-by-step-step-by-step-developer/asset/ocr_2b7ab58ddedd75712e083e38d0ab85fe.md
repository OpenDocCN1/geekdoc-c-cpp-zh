# Quick reference

| To | Do this |
|---|---|
| Declare a delegate type | Write the keyword delegate, followed by the return type, followed by the name of the delegate, followed by any parameter types. For example:
delegate void MyDelegate(); |
| Create an instance of a delegate initialized with a single specific method | Use the same syntax you use for a class or structure: write the keyword new, followed by the name of the type (the name of the delegate), followed by the argument between parentheses. The argument must be a method whose signature exactly matches the signature of the delegate.
private void MyMethod() { ... }
MyDelegate del1 = new MyDelegate(this.myMethod); |
| Invoke a delegate | Use the same syntax as a method call. For example:
myDelegate del1;
del(); |
| Declare an event | Write the keyword event, followed by the name of the type (the type must be a delegate type), followed by the name of the event. For example:
class MyClass
{
    public delegate void MyDelegate();
    ...
    public event MyDelegate MyEvent;
} |
| Subscribe to an event | Create a delegate instance (of the same type as the event) and attach the delegate instance to the event by using the += operator. For example:
class MyEventHandlingClass
{
    private MyClass myClass = new MyClass();
    ...
    public void Start()
    {
        myClass.MyEvent +=
            new MyClass.MyDelegate(this.eventHandlingMethod);
    }
    private void eventHandlingMethod()
    {
        ...
    }
}
You can also get the compiler to generate the new delegate automatically simply by specifying the subscribing method:
public void Start()
{
    myClass.MyEvent +=
        this.eventHandlingMethod;
} |