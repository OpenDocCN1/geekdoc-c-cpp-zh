Block: One statement is a block. Zero or multiple statements in curly braces and separated by “;” is also a block, according to number orthogonality. For example, i=i+2; is a block. (i=i+2; for (k=0; k<1; k=k+1) {i=i+1; s=2+1;}) is also a block.

11. The following syntax graph defines the identifiers of a programming language, where alpha is the set of characters “a” through “z” and “A” through “Z,” digit is the set of characters “0” through “9,” and underscore is the character “_.”

![](bbox=[0.306, 0.216, 0.662, 0.303])

+   11.1 Which of the following strings can be accepted by the syntax graph (choose all correct answers)?
+   [ ] _FooBar25 [ ] 2_5fooBar [ ] Foo&Bar [ ] 12.5 [ ] Foo2bar

11.2 Give the syntax graph that defines the identifiers always starting with a letter from the set alpha.

11.3 Give the BNF definition equivalent to the syntax graph of the question above.

12. Given the C program below, answer the following questions.

```
#define minl(x,y) ((x < y) ? x : y)
#define min 10
#include <stdio.h>
int min2(int x, int y) {
    if (x < y) return x;
    else return y;
}
main() {
    int a, b;
    scanf("%d %d", &a, &b);
    if (b < min) {
        printf("input out of range\n");
    } else {
        a = minl(a, b++);
        printf("a = %d, b = %d\n", a, b);
        a = min2(a, b++);
        printf("a = %d, b = %d\n", a, b);
    }
}
```

12.1 Give the exact C code of the statement “a = minl (a, b++);” after macro processing.

12.2 Give the exact C code of the statement “a = min2 (a, b++);” after macro processing.

12.3 Give the exact C code of the statement “if (b < min)” after macro processing.

12.4 Assume 60 and -30 are entered as inputs. What is the exact output of the program?