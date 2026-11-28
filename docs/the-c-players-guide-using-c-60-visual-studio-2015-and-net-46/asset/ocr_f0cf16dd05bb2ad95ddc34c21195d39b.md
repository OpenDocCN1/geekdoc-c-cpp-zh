In the vast majority of cases, delegates are not used to call more than one method at a time, while events quite often are. So many C# programmers don't see delegates that reference more than one method at a time, and make the incorrect assumption that they can't handle it at all.

A more accurate way to think of it is more along the lines of an event being a property-like wrapper around a delegate. Specifically, what we've seen up until now is similar to an auto-implemented property. Let's look back at our earlier example with our **NumberChanged** event:

```
public event EventHandler<NumberChangedEventArgs> NumberChanged;
```

The compiler expands this into code that looks more like this:

```
private EventHandler<NumberChangedEventArgs> numberChanged; // The wrapped delegate.
public event EventHandler<NumberChangedEventArgs> NumberChanged
{
    add { numberChanged += value; } // Defines behavior when a method subscribes.
    remove { numberChanged -= value; } // Defines behavior when unsubscribing.
}
```

Wrapping the delegate like this prevents people from outside of the class from invoking the delegate directly (in other words, you can't raise an event from outside of the class that it exists in) as well as from mucking with the methods that are contained in the delegate chain.

Interestingly, the code above is actually completely legal code. If you don't like the default implementation of an event, you can write code that looks like the previous sample and do something different or additional with it. In practice, it's rare to have a real need to deviate from the standard pattern, but it is allowed.

One complication with explicitly implementing the **add** and **remove** parts for an event like this is that you can no longer invoke the event directly. Instead, you have to invoke the delegate that it wraps (**numberChanged** instead of **NumberChanged**, in this specific case). That's because you've created custom behavior for what it means to **add** or **remove** a method to an event and the normal rules aren't guaranteed to apply. For instance, it's possible that the event doesn't even wrap a delegate at all anymore, or that it subscribes or unsubscribes from multiple delegates, depending on certain conditions. Since the compiler can't guarantee what it means to raise the event anymore, the programmer must determine what it means.

# Try It Out!

**Delegates and Events Quiz.** Answer the following questions to check your understanding. When you're done, check your answers against the ones below. If you missed something, go back and review the section that talks about it.

+   1. **True/False.** Delegates allow you to assign methods to variables.
+   2. **True/False.** You can call and run the method currently assigned to a delegate variable.
+   3. **True/False.** Events allow one object to notify another object when something occurs.
+   4. **True/False.** Any method can be attached to a specific event.
+   5. **True/False.** Once attached to an event, a method cannot be detached from an event.