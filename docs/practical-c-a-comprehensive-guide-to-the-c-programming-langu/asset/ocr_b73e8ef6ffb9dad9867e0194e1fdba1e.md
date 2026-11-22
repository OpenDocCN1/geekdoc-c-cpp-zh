```
:
);

printf("The result is %d\n", result);

return 0;
}
```

In this case, we are adding the value of `data` to the constant value 10 and storing the result in the `result` variable.

# The clobber list

Finally, we have the clobber list. This is where we list the registers that will be modified by the assembly code. This is useful because it tells the compiler not to store important values in these registers around the assembly code.

Here's an example:

C:

```
#include <stdio.h>

int main() {
    int result;
    __asm__ ("movl $5, %%eax; movl %%eax, %0"
             : "=r" (result)
             :
             : "%eax"
    );

    printf("The result is %d\n", result);

    return 0;
}
```

In this case, we are specifying that the assembly code will modify the `%eax` register.