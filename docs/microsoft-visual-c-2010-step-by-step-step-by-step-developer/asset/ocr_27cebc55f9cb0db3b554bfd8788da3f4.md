The keyword out is short for output. When you pass an out parameter to a method, the method must assign a value to it. The following example does not compile because DoInitialize does not assign a value to param:

```
static void DoInitialize(out int param)
{
    // Do nothing
}
```

However, the following example does compile because DoInitialize now assigns a value to param:

```
static void DoInitialize(out int param)
{
    param = 42;
}
```

Because an out parameter must be assigned a value by the method, you're allowed to call the method without initializing its argument. For example, the following code calls DoInitialize to initialize the variable arg, which is then displayed on the console:

```
static void DoInitialize(out int param)
{
    param = 42;
}
```

```
static void Main()
{
    int arg; // not initialized
    DoInitialize(out arg);
    Console.WriteLine(arg); // writes 42
}
```

You will examine ref parameters in the next exercise.

# Use ref parameters

+   1. Return to the Parameters project in Visual Studio 2010.

+   2. Display the Pass.cs file in the Code and Text Editor window.

+   3. Edit the Value method to accept its parameter as a ref parameter.

The Value method should look like this:

```
class Pass
{
    public static void Value(ref int param)
    {
        param = 42;
    }
    ...
}
```