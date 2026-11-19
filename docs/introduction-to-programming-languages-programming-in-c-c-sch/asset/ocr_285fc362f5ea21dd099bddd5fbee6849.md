```
```c
#include <stdio.h>
#include <stdlib.h> // malloc
#include <math.h> // double pow(double, double)
#define columns 8 // The example limits the size to 7 columns
#define rows 256 // 256 = pow(2, 8)
char **gcode(int n);
void main() {
    char *g; int i, n, p;
    printf("please enter an integer n for n-bit Gray code\n");
    scanf("%d", &n); // Note: 0 < n < columns
    g = gcode(n); // Call recursive gcode function
    p = (int) pow(2, n);
    for (i=0; i<p; i++) {
        printf("%s\n", g[i]); // Print each element in array
    }
}
```
```

```
```c
char **gcode(int n) {
    int i, j, p, q;
    char **sizem, **sizen; // pointers to 2-D arrays
    p = (int) pow(2, n); // The length of size-n-code
    q = (int) p/2; // create an array of pointers
    sizem = (char **) malloc(sizeof(char[rows]));
    for (i = 0; i<p; i++) {
        sizen[i] = (char *) malloc(sizeof(char[columns]));
    }
    if (n<=1) { // stopping condition
        sizen[0][0] = '0';
        sizen[0][1] = '1'; // add terminator
        sizen[1][0] = '1';
        sizen[1][1] = '0'; // add terminator
        return sizen;
    }
    else {
        sizem = gcode(n-1);
        for (i = 0; i < q; i++) {
            sizen[i][0] = '0';
            for (j = 1; j<=n; j++) {
                sizen[i][j] = sizem[i][j-1];
            }
        }
        for (i = 0; i < q; i++) {
            sizen[q+i][0] = '1';
            for (j = 1; j<=n; j++) {
                sizen[q+i][j] = sizem[q-i-1][j-1];
            }
        }
    }
    for (i = 0; i < q; i++)
        free(sizem[i]); // free each row
```
```

![](bbox=[0.6, 0.55, 0.85, 0.78])