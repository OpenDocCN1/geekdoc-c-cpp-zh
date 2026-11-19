Line 13 creates a Vector object called v2 and initializes every attribute to zero. Please remember that C does not initialize the attributes. Attributes must be initialized explicitly. Line 15 copies v1's attributes to v2's attributes. The attributes are copied from v1 to v2 one by one. Line 15 is equivalent to

```
```c
v2.x = v1.x;
v2.y = v1.y;
v2.z = v1.z;
```
```

The values of the two objects' attributes are the same: v2.x is 3, v2.y is 6, and v2.z is -2. Since v1 and v2 occupy different addresses in the call stack, changing the attributes of v1 does not affect the attributes of v2 and vice versa. Line 17 changes v1.x; line 18 changes v2.y. The effects are limited to the corresponding addresses. As a result, lines 19 and 20 print different values.

Lines 15, 17, and 18 are analogous to the following example using int. Even though a and c have the same value after int c = a;, their values can be modified independently in the subsequent lines.

```
```c
int a = 5;
int c = a; // c and a have the same value, 5
a = -6; // a is -6, c is still 5
c = 19; // c is 19, a is still -6
```
```

Even though Vector is a type and assignment = is supported, the type does not have all the properties of built-in types (int, char, double, etc.). For example, we cannot use == or != to compare two Vector objects:

```
```c
Vector v1;
Vector v2;
v1.x = 1;
v1.y = 2;
v1.z = 3;
v2.x = 0;
v2.y = -1;
v2.z = -2;
if (v1 != v2)
{
    printf("v1 and v2 are different.\n");
}
```
```

When compiling this function, gcc will say:

```
```
invalid operands to binary !=
```
```

If we want to compare two Vector objects, we have to write a function that compares the attributes, for example,

```
```c
int equalVector(Vector v1, Vector v2)
// return 0 if any attribute is different, 1 if all attributes are equal
{
    if (v1.x != v2.x) { return 0; }
```
```