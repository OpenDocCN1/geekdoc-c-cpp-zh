```
int main() {
FILE *fp;
char buffer[100];
fp = fopen("test.txt", "r");
if (fp == NULL) {
printf("Error opening file\n");
return 1;
}
while (fgets(buffer, sizeof(buffer), fp) != NULL) {
printf("%s", buffer);
}
fclose(fp);
return 0;
}
```

In this code, `fgets(buffer, sizeof(buffer), fp)` reads a line from `fp` but never reads more characters than can fit into `buffer`, thereby preventing buffer overflow.

# Risks of Buffer Overflow and Usage of fgets() Over gets()

Consider an alternative function, `gets()`, which reads a line from `stdin` into a buffer. The `gets()` function does not have a way to limit input size, which makes it vulnerable to buffer overflow. This is why its use is discouraged, and it has been removed from the latest versions of the C standard.

Let's observe an example of using `gets()`:

C:

```
#include <stdio.h>
```