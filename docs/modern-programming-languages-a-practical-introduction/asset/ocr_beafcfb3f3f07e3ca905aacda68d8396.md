# 21.6 Spurious Cost Models

Here is a C program that calls a function max 100,000,000 times:

```
```c
int max(int i, int j) {
    return i>j?i:j;
}

int main() {
    int i,j;
    double sum = 0.0;
    for (i=0; i<10000; i++) {
        for (j=0; j<10000; j++) {
            sum += max(i,j);
        }
    }
    printf("%d\n", sum);
}
```
```

If the line that makes the function call, sum += max(i,j), is replaced with a direct computation, sum += (i>j?i:j), how much faster will the program be?

The proposed change replaces a function call with the body of the called function (an optimization called inlining). Sometimes this is a good idea, because of the overhead involved in making a function call. The language system must jump to the called function and set up an activation record for it. When the function returns, it must clean up the activation record and return to the caller. For functions of any significant length this overhead is much smaller than the cost of executing the function body, and so not worth worrying about. But a call of a really simple function like max might spend more time on overhead than it does actually executing the function body. Since this program does almost nothing but call max over and over, it might well be something like twice as fast with the proposed change.

This is a little cost model for function calls that many programmers carry around. It guides them toward solutions that use inline code instead of function calls for short functions. (In C it also guides programmers toward solutions that use macros instead of function calls.) It is just another piece of the cost-model knowledge that experienced programmers use.

Unfortunately, this particular cost model is often wrong, because any respectable C compiler can perform inlining automatically. A compiler might have various optimization options; on Unix systems, the current version of the GNU C compiler does inlining for small functions when the -O2 optimization flag is set. But most modern C compilers are capable of making this optimization automatically. With