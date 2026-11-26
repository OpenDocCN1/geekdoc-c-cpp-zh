```
01 #include <stdio.h>
02 #include <stdlib.h>
03
04 static void create(void) __attribute__ ((constructor));
05 static void destroy(void) __attribute__ ((destructor));
06
07 int main(void) {
08 printf("create: %p.\n", create);
09 printf("destroy: %p.\n", destroy);
10 exit(EXIT_SUCCESS);
11 }
12
13 void create(void) {
14 puts("create called.\n");
15 }
16
17 void destroy(void) {
18 puts("destroy called.");
19 }
```