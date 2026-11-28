```
{
    // Handle the exception here
}
finally
{
    // This code will always get execute, regardless of what
    // happens in the try-catch block.
}
```

This is important, so let me repeat myself: the stuff in the finally block gets executed no matter how you leave the try-catch block. Error, return statement, reaching the end. It doesn't matter.

Related to this, you're not allowed to put return statements inside of finally blocks. We may already be returning when we hit the finally block, or we may be in the process of handling an exception. Allowing return statements here just doesn't make any sense so it's banned.

This brings up an interesting thing, though. finally blocks get attached to exception handling in many people's minds. (Perhaps it's because it's always discussed in chapters about exception handling, like this one.) People start to think of it as a way to ensure that a chunk of code always gets executed, regardless of whether there was an error or not.

That much is true, but interestingly, you can use a try-finally block all by itself, with no connections to exceptions or catching them:

```
private static int numberOfTimesMethodHasBeenCalled = 0;

public static int RandomMethod(int input)
{
    try
    {
        if(input == 0) return 17;
        if(input == 1) return -2;
        if(input == 2) return -11;

        return 5;
    }
    finally
    {
        numberOfTimesMethodHasBeenCalled++;
    }
}
```

In this case, no matter how we return from the method, the code in the finally block will always get executed. (There's a lot of better ways to write this particular code, but it illustrates the point.)

# Exception Filters

Sometimes, you only want to catch an exception in certain specific cases. For instance, some libraries utilize a set of error codes, a specific value in a property on a custom-made Exception type, or just use different text in the Message property of the exception to determine what went wrong.

In this case, there's a high likelihood that you don't want to handle every single error state in the exact same way. You may not even want to handle some at all, or leave for something higher up in the call stack to worry about. The reality is, you don't always want to handle all exceptions of the same type in the exact same way or at the exact same time.