11.15 Assume rptr is a pointer to a Rectangle structure. Which of the expressions, A, B, or C, is equivalent to the following expression:

```
rptr->width
```

+   A) *rptr. width
+   B) (*rptr). width
+   C) rptr. (*width)

# 11.11 Unions

CONCEPT: A union is like a structure, except all the members occupy the same memory area.

A union, in almost all regards, is just like a structure. The difference is that all the members of a union use the same memory area, so only one member can be used at a time. A union might be used in an application where the program needs to work with two or more values (of different data types), but only needs to use one of the values at a time. Unions conserve memory by storing all their members in the same memory location.

Unions are declared just like structures, except the key word union is used instead of struct. Here is an example:

```
union PaySource
{
   short hours;
   float sales;
};
```

A union variable of the data type shown above can then be defined as

```
PaySource employee1;
```

The PaySource union variable defined here has two members: hours (a short), and sales (a float). The entire variable will only take up as much memory as the largest member (in this case, a float). The way this variable is stored on a typical PC is illustrated in Figure 11-5.

# Figure 11-5

![](bbox=[0.3, 0.75, 0.7, 0.85])

As shown in Figure 11-5, the union uses four bytes on a typical PC. It can store a short or a float, depending on which member is used. When a value is stored in the sales member, all four bytes are needed to hold the data. When a value is stored in the hours member, however, only the first two bytes are used. Obviously, both members can't hold values at the same time. This union is demonstrated in Program 11-9.