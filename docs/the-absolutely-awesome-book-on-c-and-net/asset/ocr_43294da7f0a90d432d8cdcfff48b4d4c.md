```
methodInvokedDelegate += value;
Console.WriteLine("Added event handler.");
}

remove
{
    methodInvokedDelegate -= value;
    Console.WriteLine("Removed event handler.");
}
}

public void Method(int argument)
{
    methodInvokedDelegate?.Invoke(this, new
    MethodEventArgs(argument));
}
```

The code above adds logging to both operations. We can test it with the following code:

```
var instance = new InstrumentedNotifyingClass();
EventHandler<MethodEventArgs> handler = (sender, eventArgs) =>
{
    Console.WriteLine($"Event handler called with {eventArgs.
Argument}.");
};

instance.MethodInvoked += handler;
instance.Method(42);
instance.MethodInvoked -= handler;
```

The output to console will reflect the exact order of calls:

Added event handler.
Event handler called with 42.
Removed event handler.

Although the events can be customized in such a way, it is rarely done in production code and you should avoid it unless you have a good reason for it.