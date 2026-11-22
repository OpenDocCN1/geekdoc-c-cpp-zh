+   3. Add the code to return values from the exception-handling code (Listing 11.16).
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
    if ([[LocalException name]
        isEqualToString: @"Exception1"])
    {
        NS_VALUERETURN(0);
    }
    else if ([[LocalException name]
        isEqualToString: @"Exception2"])
    {
        NS_VALUERETURN(1);
    }
    else
    {
        [LocalException raise];
    }
}
NS_ENDHANDLER
.
.
}
```

Listing 11.16 The main.m program.