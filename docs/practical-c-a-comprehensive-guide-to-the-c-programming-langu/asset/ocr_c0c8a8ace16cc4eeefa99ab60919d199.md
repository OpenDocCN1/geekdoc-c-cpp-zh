```
goto LOOP;
}
printf("value of a: %d\n", a);
a++;
}while(a < 20);

return 0;
}
```

This code jumps back to the start of the loop whenever `a` equals 15, skipping the `printf` statement. However, according to the Power of 10 rules, this kind of construct should be avoided because it can make code more complex and harder to understand or statically analyse.

Instead, we should use simple control flow constructs. The equivalent, Power of 10 compliant code might look like this:

# C:

```
#include <stdio.h>

int main() {
    for(int a = 10; a < 20; ++a) {
        if(a == 15) {
            continue; // skip the iteration
        }
        printf("value of a: %d\n", a);
    }
    return 0;
}
```

1.2. `setjmp` and `longjmp` constructs: These are used in C for non-local jumps, another form of control flow that Power of 10 advises against because it makes static analysis and code review difficult.