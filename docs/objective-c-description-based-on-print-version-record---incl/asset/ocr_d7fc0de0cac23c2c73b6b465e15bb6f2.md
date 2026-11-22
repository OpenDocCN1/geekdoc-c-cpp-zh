# Declaring Functions Using Prototypes

In the previous example, we defined the function in the code before calling it, so Objective-C knew about the `greeter()` function before it was called. But the function definition can also come after the call to that function in your code, like this:

```
#include <stdio.h>

int main()
{
    greeter();
    return 0;
}

void greeter()
{
    printf("Hello there. ");
}
```

In this case, you must tell Objective-C about the `greeter()` function with a function prototype:

```
#include <stdio.h>

void greeter(void);

int main()
{
    greeter();
    return 0;
}

void greeter()
{
    printf("Hello there. ");
}
```