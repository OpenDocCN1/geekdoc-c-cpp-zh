```
#include <stdio.h>

void greeter()
{
    printf("Hello there.");
}

.
.
.
```

Listing 4.1 Starting function.m.

```
#include <stdio.h>

void greeter()
{
    printf("Hello there.");
}

int main()
{
    greeter();
    return 0;
}
```

Listing 4.2 The function.m program.

# Defining a Function

In this first task, we’ll put to work the example introduced in the chapter opener: the greeter() function.

# To create a function:

+   1. Create a new program named function.m.
+   2. In function.m, enter the code shown in Listing 4.1. This code creates the greeter() function.
+   3. Add the code shown in Listing 4.2. This code adds the main() function and the call to the greeter() function.
+   4. Save function.m.
+   5. Run the function.m program. You should see the following: Hello there.