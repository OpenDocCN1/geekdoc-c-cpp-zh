+   1) Name of the function.
+   2) The type and order of each parameter the function takes.
+   3) The return type of the function.

For printf, the first parameter is a string, and the other parameters are optional parameters whose types correspond to the variables designated to print out by the printf statement. Printf returns an integer representing the number of bytes printed, but typically speaking, it's not a value we need to know. If a function's return type is void, or if we do not need to use the information the function returns to us, we typically call the function on a line by itself, as printf is usually called.

# rand function

A useful function from the stdlib library is the rand function. This function takes in 0 parameters and returns a single integer. In particular, the integer returned is a random integer in between 0 and 32767 (2^15 - 1).

For example, if you want to pick a random integer in between 1 and 100, you could do the following:

```
int x = 1 + rand()%100;
```

Any non-negative integer mod 100 will return a value between 0 and 99 inclusive. Adding 1 to this yields an integer between 1 and 100 inclusive.

# Example Program Using rand

```
// Arup Guha
// 2/25/2010
// Program that prints out a random number in the range
// [1,100].

#include <stdio.h>

int main() {

    int x = rand()%100 + 1;
    printf("%d\n", x);
    return 0;
}
```

Running this program multiple times will yield the EXACT same result. The reason for this is that there is no such thing as truly random numbers. Instead, the random number generator in C is known as a pseudorandom number generator. It uses a formula to "calculate" the next random number. But, in order to use that formula, it