First, when you use a null propagator, it actually copies the object before it into a new variable. (The earlier code that shows what a null propagator turns into illustrates this by copying highScoreManager into the local manager variable.) This prevents situations where a value might become null after the null check, but before using it. This can happen in a multi-threaded application if the variable in question is shared by multiple threads. We make a local cached copy instead, and use that afterwards.

Second, when these operators "fail," they produce a null value. This is fine if you're working with a reference type, because those can handle a null value just fine. But it causes problems if we're using a value type. Imagine if we were trying to get the score (an int) instead of the name, as shown below:

```
int? score = highScoreManager?.Scores[0]?.Score;
```

Because the null propagators might return null, this expression doesn't evaluate to a plain int, but rather a nullable int. (We discussed nullable types in the previous section.)

If we want to make sure it gets turned back into a non-null value, we would simply use the null-coalescing operator (??) from the previous section to turn nulls into some other specific value:

```
int score = highScoreManager?.Scores[0]?.Score ?? 8;
```

In this case, we either get the score we wanted or we get the fallback value of 0 if we encounter any nulls.

The third point of note is that while there is a ?, and a ?] null propagator, there is no ?() operator. The following won't work:

```
Func<string, string> delegateMethod = null;
string resultOfMethod = delegateMethod("3"); // Invalid...
```

The workaround is to invoke the delegate with the Invoke method, instead of directly invoking the object:

```
Func<string, string> delegateMethod = null;
string resultOfMethod = delegateMethod.Invoke("3"); // Valid...
```

Here is a second example with an event:

```
public class SimpleClassWithAnEvent
{
    public event EventHandler<EventArgs> SomethingHappened;
    public void OnSomethingHappened()
    {
        SomethingHappened?.Invoke(this, EventArgs.Empty);
    }
}
```

This is actually a better and more concise way to write our event raising code than we learned about in Chapter 33, because it handles the situation where the event itself is just about to become null. (The ?. operator makes a local copy to protect against that exact scenario.)

# Command Line Arguments

Not all programs have a user sitting in front of them typing commands or pushing buttons. A second option is to allow the program to take command line arguments, supplied to the program at the time of launch. This allows you to put your program in scripts, and run it as a part of a larger automated task.

Let's say you have a program called Add.exe that adds two numbers together. Instead of asking the user to type in two numbers, as an alternative, the user can specify those numbers on the command line when they start the Add.exe program. From a command prompt, this might look like this:

```
C:\Users\RB\Documents>Add.exe 3 5
```