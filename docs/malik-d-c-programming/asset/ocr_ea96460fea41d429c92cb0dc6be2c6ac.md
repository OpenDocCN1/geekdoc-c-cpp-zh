```
```cpp
*p = 25;
```
```

stores 25 into the first memory location, and the statements:

```
```cpp
p++; // p points to the next array component
```
```

```
```cpp
*p = 35;
```
```

store 35 into the second memory location. Thus, by using the increment and decrement operations, you can access the components of the array. Of course, after performing a few increment operations, it is possible to lose track of the first array component. C++ allows us to use array notation to access these memory locations. For example, the statements:

```
```cpp
p[0] = 25;
```
```

```
```cpp
p[1] = 35;
```
```

store 25 and 35 into the first and second array components, respectively. That is, p[0] refers to the first array component, p[1] refers to the second array component, and so on. In general, p[j] refers to the (j + 1)th array component. Unlike using pointer arithmetic, after the preceding statements execute, p still points to the first array component. The following for loop initializes each array component to 0:

```
```cpp
for (j = 0; j < 10; j++)
```
```

```
```cpp
p[j] = 0;
```
```

in which j is an int variable.

When the array notation is used to process the array pointed to by p, p stays fixed at the first memory location. Moreover, p is a dynamic array created during program execution.

> > NOTE
> > The statement:
> > ```cpp
> > int list[5];
> > ```
> > declares list to be an array of five components of type int. Recall from Chapter 8 that list itself is a variable, and the value stored in list is the base address of the array—that is, the address of the first array component. Suppose the address of the first array component is 1000. Figure 12-6 shows list and the array list.

![](bbox=[0.281, 0.725, 0.887, 0.905])

FIGURE 12-6 list and array list