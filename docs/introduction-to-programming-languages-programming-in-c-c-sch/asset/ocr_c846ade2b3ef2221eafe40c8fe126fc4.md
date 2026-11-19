```
i = 5 m = 3 n = 4
i = 5 j = 4    // notice that j is changed
i = 5 m = 4 n = 5
i = 4 m = 3 n = 4    // notice that i is changed immediately
i = 4 j = 4
```

This program is basically the same as the call-by-value example, except that the modification to the variable n in the foo function is passed to the variable j in the main program, in the first call, and is immediately passed to i in the second call to foo.

**Call-by-address:** It is also called call-by-pointer. The address of the actual parameter is passed into a local variable of the function. The actual parameter can be an address value or a pointer variable. You can use the address to modify directly the actual parameter pointed to by the address. You can also modify the address value stored in the formal parameter. However, this modification will not modify the actual parameter. In fact, for the pointer variable itself, call-by-value is applied. In the following example, we demonstrate parameter passing by call-by-address.

```
#include <stdio.h>
void foo(int *n) {
    printf("n = %d\n", *n);    // print the variable value pointed to by n
    *n = 30;    // modify the variable value pointed to by n
    printf("n = %d\n", *n);    // print the variable value pointed to by n
again
    n = 0;    // Modify the pointer itself.
}
void main() {
    int i = 15;
    foo(&i);
    printf("i = %d\n", i);
    i = 10;
    foo(&i);
    printf("i = %d\n", i);
}
```

The output of the program is

```
n = 15
n = 30
i = 30
n = 10
n = 30
i = 30
```

In the main program, we have a local variable i, initialized to 15. We then call function foo using &i, the address of variable i. The actual parameter is the address value (a pointer) to i, not the variable i itself. In the function definition body, the formal parameter is a pointer to an integer. We use the pointer to modify the variable *n pointed to by n, which is in fact i. Thus, we have indirectly modified variable i in the main() function. When the control exits the function, i remains modified. As the last statement in the function, we modify n itself. However, this modification will not have an impact on the address value