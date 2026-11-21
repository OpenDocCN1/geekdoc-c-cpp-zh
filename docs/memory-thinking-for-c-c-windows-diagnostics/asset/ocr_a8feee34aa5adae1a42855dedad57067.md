# # Pointers to Structures

![](bbox=[0.135, 0.21, 0.87, 0.5])

A structure has its address. A pointer to a structure is a memory cell that contains that address. It has its own address.

The code example corresponding to the memory diagram:

```
```cpp
OuterStruct *pMyStruct = &myStruct;
myStruct;     // 2ab1004
pMyStruct;    // 2ab1004
&pMyStruct;   // 2ab1216
```
```