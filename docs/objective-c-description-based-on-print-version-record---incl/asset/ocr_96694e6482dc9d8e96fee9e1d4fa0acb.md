+   3. Enter the code to add an else block (Listing 11.12).

You'll use this block in a later task to pass any uncaught exceptions back up the call stack.

+   4. Save main.m.

```
NS_DURING
{
    .
    .
    .
}
NS_HANDLER
{
    if ([[localException name]
        isEqualToString: @"Exception1"])
    {
        .
        .
        .
    }
    else if ([[localException name]
        isEqualToString: @"Exception2"])
    {
        .
        .
        .
    }
    else
    {
        .
        .
        .
    }
}
NS_ENDHANDLER
.
.
}
```

Listing 11.12 The main.m program.