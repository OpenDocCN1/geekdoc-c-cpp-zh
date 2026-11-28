```
int x = 3;
double y = 6.022;
Method1(x);
void Method1(int n)
{
    int a = 3;
    int b = 6;
}
```

Let's fast forward to the point where Method1 is called. Like before, a frame for Method1 is placed on the stack. A place is also created for the parameter n.

![](bbox=[0.38, 0.26, 0.62, 0.5])

Before control transfers to Method1, the arguments Main supplies for Method1's parameters are copied into their respective memory locations. Method1 was called like Method1(x), so the value currently in the variable x is copied into the parameter n. It is its own variable and has its own copy of the data. x and n are separate from each other.

![](bbox=[0.38, 0.62, 0.62, 0.85])

If Method1 had multiple parameters, we would do the same thing for them. Parameters and local variables are mostly the same things, just that parameters are initialized as the method is being called by values provided in the calling method. In contrast, local variables are initialized only once inside of the method.