# Reconstructing C/C++ Code: Part 3

Next we combine more mixed statements into C/C++ language code:

```
int a, b;
int *pa, *pb;

pa = &a;
pb = &b;

*pa = 1;
*pb = 1;

ecx = *pb;
ecx = ecx + *pa;
*pb = ecx;    ; *pb = *pb + *pa;

ecx = *pb;
ecx = ecx * 2;    ; *pb = *pb * 2;
*pb = ecx;
```