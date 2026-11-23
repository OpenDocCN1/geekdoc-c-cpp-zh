The str2 pointer will automatically be deleted when you return from funcOne() or when an exception is thrown.

Of course, you should only allocate something dynamically if you have a good reason to do so. For example, in the previous funcOne() function, there is no good reason to make str2 a dynamically allocated string. It should just be a stack-based string variable. It’s merely shown here as a compact example of the consequences of throwing exceptions.

> NOTE With smart pointers, or other RAII objects (see Chapter 28), you never have to remember to free the underlying resource: the destructor of the RAII object does it for you, whether you leave the function via an exception or leave the function normally.

# Catch, Cleanup, and Rethrow

Another technique for avoiding memory and resource leaks is for each function to catch any possible exceptions, perform necessary cleanup work, and rethrow the exception for the function higher up the stack to handle. Here is a revised funcOne() with this technique:

```
void funcOne()
{
    string str1;
    string* str2 = new string();
    try
    {
        funcTwo();
    }
    catch (...) {
        delete str2;
        throw; // Rethrow the exception.
    }
    delete str2;
}
```

This function wraps the call to funcTwo() with an exception handler that performs the cleanup (calls delete on str2) and then rethrows the exception. The keyword throw by itself rethrows whatever exception was caught most recently. Note that the catch statement uses the ... syntax to catch any exception.

This method works fine, but is messy. In particular, note that there are now two identical lines that call delete on str2: one to handle the exception and one if the function exits normally.

> WARNING The preferred solution is to use smart pointers or other RAII classes instead of the catch, cleanup, and rethrow technique.