# Pointer to Pointer to Structure

```
MyStruct *phyStruct = &myStruct;
MyStruct **ppMyStruct = &phyStruct;
```

![](bbox=[0.25, 0.31, 0.72, 0.37])

We can also have pointers to pointers to structures and so on, with double and more dereferences needed to get the value. We'll see why we need double pointers later when we discuss passing parameters to functions.

The code example:

```
MyStruct *pMyStruct = &myStruct;
MyStruct **ppMyStruct = &pMyStruct;
```