as a ref parameter, you must also prefix the argument with the ref keyword. This syntax provides a useful visual cue to the programmer that the argument might change. Here's the preceding example again, this time modified to use the ref keyword:

```
```csharp
static void DoIncrement(ref int param) // using ref
{
    param++;
}

static void Main()
{
    int arg = 42;
    DoIncrement(ref arg); // using ref
    Console.WriteLine(arg); // writes 43
}
```
```

This time, you pass to the DoIncrement method a reference to the original argument rather than a copy of the original argument, so any changes the method makes by using this reference also change the original argument. That's why the value 43 is displayed on the console.

The rule that you must assign a value to a variable before you can use the variable still applies to ref arguments. For example, in the following example, arg is not initialized, so this code will not compile. This failure occurs because param++ inside DoIncrement is really arg++, and arg++ is allowed only if arg has a defined value:

```
```csharp
static void DoIncrement(ref int param)
{
    param++;
}

static void Main()
{
    int arg; // not initialized
    DoIncrement(ref arg);
    Console.WriteLine(arg);
}
```
```

# ## Creating out Parameters

The compiler checks whether a ref parameter has been assigned a value before calling the method. However, there might be times when you want the method to initialize the parameter. You can do this with the out keyword.

The out keyword is similar to the ref keyword. You can prefix a parameter with the out keyword so that the parameter becomes an alias for the argument. As when using ref, anything you do to the parameter, you also do to the original argument. When you pass an argument to an out parameter, you must also prefix the argument with the out keyword.