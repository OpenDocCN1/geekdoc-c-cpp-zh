point, potentially from an entirely different place in the application code, the application would crash if the value had been removed from memory by then. So the compiler goes ahead and stores that value away in a safe location (anywhere but the function stack does the job), in case it is used later.

From a technical perspective, the location where that data gets stored away is important.
The compiler creates an anonymous class, and an instance of that class is created inside
GetClosureFunction. The anonymous function is created as a function inside that anonymous
class — if the closure functionality weren’t required here, that anonymous function would just
be created in the class where GetClosureFunction also lives. Finally, the local variable val is
actually not a local variable anymore; instead it is a field in the anonymous class.

As a result, internalAdd now references the function that is in the anonymous class instance.
That instance also contains the data, which is stored for as long as a reference to internalAdd is
kept around.

The following code shows the schema that is implemented by the compiler in this case. You can
use the Reflector tool to see this for yourself. All auto-generated names have been changed and
the code cleaned up a bit for readability.

```
[CompilerGenerated]
private sealed class DisplayClass {
    public int val;

    public int AnonymousFunction(int x) {
        return x + this.val;
    }
}

private static Func<int, int> GetClosureFunction() {
    DisplayClass displayClass = new DisplayClass();
    displayClass.val = 10;
    Func<int, int> internalAdd = displayClass.AnonymousFunction;

    Console.WriteLine(internalAdd(10));

    displayClass.val = 30;
    Console.WriteLine(internalAdd(10));

    return internalAdd;
}
```

Back to the idea of dynamically generated functions for a moment: it is now possible to create
new functions out of thin air that vary in behavior depending on parameters. For instance, here’s
a function that adds a static value to a parameter:

```
private static void DynamicAdd() {
    var add5 = GetAddX(5);
    var add10 = GetAddX(10);

    Console.WriteLine(add5(10));
    Console.WriteLine(add10(10));}
```