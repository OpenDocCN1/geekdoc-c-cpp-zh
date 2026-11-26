This piece of code gets integer numbers from the keyboard and sum only the even ones. Indeed, the condition of the if statement is true when the remainder of the division by two of the inserted number is 1. In this case, the continue statement skips the remaining lines and return to the evaluation of the control expression (n > 0). Also this construct can easily be substituted. It is enough to rewrite the condition with a different structure:

```
int n = 1, S = 0;
while (n > 0) {
    scanf("%d", &n);
    if ((n % 2)) {
        S += n;
    }
}
printf("%d", S);
```

In this way everybody considers it a good program snippet.

# 4.5 A rounding problem

In this section we discuss an apparently trivial problem which turns out to be particularly instructive: adding N numbers xj, j = 0...N - 1. It is not a coincidence that we postponed this problem till the end of this chapter. Indeed, the numerical problems we want to discuss occur when the result implies performing many iterations.

```
#include <stdio.h>
#define N 10000000
main() {
    float S = 0., x = 7.;
    unsigned int i, iS = 0, ix = 7;
    for (i = 0; i < N; i++) {
        S += x;
        iS += ix;
    }
    printf("Using floats : %f x %d = %f\n", x, N, S);
    printf("Using integers: %d x %d = %d\n", ix, N, iS);
}
```

Listing 4.11 A program with unexpected results.

To simplify things we assume the numbers we want to add are all equal to each other. In particular, we consider the case where N = 10000000