+   3. Enter the code to add the NS_ENDHANDLER block for code you want executed after the NS_HANDLER block (Listing 11.6).
+   4. Save main.m.

```
#import <foundation/foundation.h>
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

    NS_ENDHANDLER
    {
        .
        .
        .
    }

    return 0;
}
```

Listing 11.6 The main.m program.