# Reconstructing C/C++ Code: C/C++ program

Finally we have something that looks like complete C/C++ code:

```
int a, b;
int *pa, *pb;

pa = &a;
pb = &b;

*pa = 1;
*pb = 1;

*pb = *pb + *pa;
*pb = *pb * 2;
```

If we look at the project source code PointersAsVariables.cpp, we would see exactly the same code that was compiled into our executable file that we were disassembling.