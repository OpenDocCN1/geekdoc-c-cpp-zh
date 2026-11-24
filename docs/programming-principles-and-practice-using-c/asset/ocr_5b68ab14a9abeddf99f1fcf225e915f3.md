```
*p = 7.7; // write to the (first) object pointed to by p
p[2] = 9.9; // write to the 3rd object pointed to by p
```

A pointer points to an object in memory. The “contents of” operator (also called the dereference operator) allows us to read and write the object pointed to by a pointer p:

```
double x = *p; // read the object pointed to by p
*p = 8.8; // write to the object pointed to by p
```

When applied to a pointer, the [] operator treats memory as a sequence of objects (of the type specified by the pointer declaration) with the first one pointed to by a pointer p:

```
double x = p[3]; // read the 4th object pointed to by p
p[3] = 4.4; // write to the 4th object pointed to by p
double y = p[0]; // p[0] is the same as *p
```

That’s all. There is no checking, no implementation cleverness, just simple access to our computer’s memory:

| p[0]: | p[1]: | p[2]: | p[3]: |
|---|---|---|---|
| 8.9 | | 9.9 | 4.4 |

This is exactly the simple and optimally efficient mechanism for accessing memory that we need to implement a vector.

# 17.4.3 Ranges

The major problem with pointers is that a pointer doesn’t “know” how many elements it points to. Consider:

```
double* pd = new double[3];
pd[2] = 2.2;
pd[4] = 4.4;
pd[-3] = -3.3;
```

Does pd have a third element pd[2]? Does it have a fifth element pd[4]? If we look at the definition of pd, we find that the answers are yes and no, respectively. However, the compiler doesn’t know that; it does not keep track of pointer values. Our code will simply access memory as if we had allocated enough memory. It will even access pd[-3] as if the location three doubles before what pd points to was part of our allocation: