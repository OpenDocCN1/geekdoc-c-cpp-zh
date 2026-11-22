# Parameter Mismatch Problem

To illustrate the importance of understanding stack memory layout consider this typical interface mismatch problem. Function main calls func with two parameters:

```
// main.c
int main ()
{
    int locVar;
    func (1, 2);
    return 0;
}
```

The caller is expected the callee function func to see this stack memory layout:

```
RSP -> Return address
1
2
locVar
```

However the callee expects 3 parameters instead of 2:

```
// func.c
int func (int a, int b, int c)
{
    // code to use parameters
    return 0;
}
```

Func code sees this stack memory layout:

```
RSP -> Return address
a
b
c
```

We see that parameter c coincides with locVar local main function variable, and this is clearly a software defect (bug).