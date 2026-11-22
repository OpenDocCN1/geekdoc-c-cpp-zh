# Handling Exceptions

When an exception occurs, you can handle that exception in an NS_HANDLER macro—that's where you place your exception-handling code, as you'll see in this task.

# To handle exceptions:

+   1. Create a program named main.m.
+   2. In main.m, enter the code shown in Listing 11.3. This code creates the NS_DURING macro.
+   3. Enter the code to add the NS_HANDLER macro, which runs when an exception occurs (Listing 11.4).
+   4. Save main.m.

```
#import <Foundation/Foundation.h>
#import <stdio.h>

int main()
{
    NS_DURING
    {
        .
        .
        .
    }

    return 0;
}
```

Listing 11.3 Starting main.m.

```
#import <Foundation/Foundation.h>
#import <stdio.h>

int main()
{
    NS_DURING
    {
        .
        .
        .
    }

    NS_HANDLER
    {
        .
        .
        .
    }

    return 0;
}
```

Listing 11.4 The main.m program.