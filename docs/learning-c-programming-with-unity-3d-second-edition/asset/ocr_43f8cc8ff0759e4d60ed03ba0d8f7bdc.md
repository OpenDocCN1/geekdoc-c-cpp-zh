The statement `public delegate void Handler();` is a type declaration. After creating the type, the variable `HandleDelegate` is created. To wait for the delegate to be handled we'll create a new Listener class that has a function that will be assigned to the `HandleDelegate` variable. The event is declared using similar syntax to the delegate with the addition of the `event` keyword.

In many cases we assumed we can only assign data to a variable. Delegates have functions assigned to them. When the delegate is called, the functions assigned are called. The assignment comes with one condition: the signatures must match. Both the delegate's declaration and the function assigned to the delegate must have matching signatures. Let's create another new class called `Listener`, which should look like the following:

```
class Listener
{
    private string Name;

    public Listener(string name)
    {
        Name = name;
    }

    public void OnDelegateHandled()
    {
        Debug.Log(Name + "'s Delegate Was Handled");
    }
}
```

When Listener is created, we assign the `OnDelegateHandled()` event to the Dispatcher's `HandleDelegate` and `HandleEvent` variables.

```
/* attach the dispatcher to ourself. */
Dispatcher dispatcher = new Dispatcher();

/* make a couple of listeners to wait for the delegate or event */
Listener sigmund = new Listener("Sigmund");
Listener frasier = new Listener("Frasier");

dispatcher.HandleDelegate += sigmund.OnDelegateHandled;
dispatcher.HandleDelegate = new Dispatcher.Handler(frasier.OnDelegateHandled);
```

Once the dispatcher and the listeners are created, we can assign delegates in one of two ways. The first is using the `+=` operator, the other is with a new `Dispatcher.Handler()` function initializer. However, something interesting happens with the second assignment.

```
dispatcher.CallHandlers();
// Frasier's Delegate Was Handled
```

Only Frasier's Delegate Was Handled, Sigmund didn't have his `OnDelegateHandled` function called when the dispatcher has its `CallHandlers()` function invoked. The `HandleDelegate` lost any previous assignments when `new Dispatcher.Handler()` was called. Clearing out a delegate is something allowed.

```
dispatcher.HandleDelegate = null;
dispatcher.CallHandlers();
// nothing is called.
```