```
Console.WriteLine("*One*");
throw new Exception("Error in one");
}
static void Two()
{
    Console.WriteLine("*Two*");
}
```

In the Main method, delegate d1 is created to reference method One; next, the address of method Two is added to the same delegate, d1 is invoked to call both methods. The exception is caught in a try/catch block:

```
static void Main()
{
    Action di = One;
    di += Two;
    try
    {
        di();
    }
    catch (Exception)
    {
        Console.WriteLine("*Exception caught*");
    }
}
```

Only the first method is invoked by the delegate. Because the first method throws an exception, iterating the delegates stops here and method Two is never invoked. The result might differ because the order of calling the methods is not defined:

```
One
Exception Caught
```

> NOTE Errors and exceptions are explained in detail in Chapter 14, “Errors and Exceptions.”

In such a scenario, you can avoid the problem by iterating the list on your own. The Delegate class defines the method GetInvocationList that returns an array of Delegate objects. You can now use this delegate to invoke the methods associated with them directly, catch exceptions, and continue with the next iteration (code file MulticastDelegatesUsingInvocationList/Program.cs):

```
static void Main()
{
    Action di = One;
    di += Two;
    Delegate[] delegates = di.GetInvocationList();
    foreach (Action d in delegates)
    {
        try
        {
            d();
        }
        catch (Exception)
        {
            Console.WriteLine("*Exception caught*");
        }
    }
}
```