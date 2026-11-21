# Pointer to Pointer to Structure

```
MyStruct *pMyStruct = &myStruct;
MyStruct **ppMyStruct = &myStruct;
```

![](bbox=[0.253, 0.313, 0.706, 0.363])

We can also have pointers to pointers to structures and so on, with double and more dereferences needed to get the value. We'll see why we need double pointers later when we discuss passing parameters to functions.

The code example:

```
MyStruct *pMyStruct = &myStruct;
MyStruct **ppMyStruct = &pMyStruct;
```