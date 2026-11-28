put into the delegate. If the method is an instance method (not static) the **object** parameter will contain the instance it is called with. If you create a delegate from a static method, this will be **null**.

Earlier, we had code that did this:

```
MathDelegate mathOperation = +Add;
```

The compiler will roughly translate this into something like this:

```
MathDelegate mathOperation = new MathDelegate(null, +Add);
```

That's just an approximation, and there's a lot of hand waving in there. I'm completely skipping over the part where the compiler turns the method name of **Add** into an actual **IntPtr**, but that information just isn't available at the C# language level. It's only known by the compiler.

Earlier, we called the delegate method by simply using parentheses and putting our parameters inside:

```
int result = mathOperation(3, 4);
```

In this case, the C# compiler will turn this into a call to the **Invoke** method it created:

```
int result = mathOperation.Invoke(3, 4);
```

Written this way, it's a little easier to see why you might want to check for **null** before invoking the method, just in case the **mathOperation** variable is **null**.

While most C# programmers like the first version of calling a delegate (without the **Invoke**) the second version is both legal (the C# compiler will let you directly call **Invoke** if you want) and is also preferred by some C# programmers. So feel free to use it if it seems preferable or more readable to you.

We'll see more of this syntactic sugar in the next section when we look at chaining.

# ## Delegate Chaining

With a name like “multicast,” you'd imagine there'd be a way to have a delegate work with multiple methods. And you're right!

Things get a little complicated when our delegate returns a value, so let's come up with another example instead of the **MathDelegate** we were looking at earlier. This time, one that doesn't return a value. It just does something with some input.

Let's design a really basic logging framework. We can start with a simple **LogEvent** class that has a **Text** property. Obviously, a real logging framework would probably have quite a bit more than this, but let's keep it simple. We're just trying to do some delegate stuff here.

```
public class LogEvent
{
  public string Text { get; }
  public LogEvent(string text)
  {
    Text = text;
  }
}
```

We'll also define a simple delegate type to handle or process these **LogEvents** in various ways: