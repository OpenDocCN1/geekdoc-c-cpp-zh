```
int *ip;
int a[10];
ip = &a[3];
```

and we would end up with ip pointing at the fourth cell of the array a (remember, arrays are 0-based, so a[0] is the first location). We could illustrate the situation like this:

![](bbox=[0.03, 0.27, 0.25, 0.36])

We'd use this ip just like the one in the previous section: *ip gives us what ip points to, which in this case will be the value in a[3].

# 8.3.1 Pointer Arithmetic

Once we have a pointer pointing into an array, we can start doing pointer arithmetic. Given that ip is a pointer to a[3], we can add 1 to ip:

```
ip + 1
```

What does it mean to add one to a pointer? In C, it gives a pointer to the cell one farther on, which in this case is a[4]. To make this clear, let's assign this new pointer to another pointer variable:

```
ip2 = ip + 1;
```

Now the picture looks like this: