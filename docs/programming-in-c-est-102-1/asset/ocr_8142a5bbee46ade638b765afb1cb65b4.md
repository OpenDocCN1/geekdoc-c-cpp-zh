```
int sum(int n) {
if (n != 0)
// sum() function calls itself
return n + sum(n-1);
else
return n;
}
```

OUTPUT
Enter a positive integer: 3
sum = 6

We can understand the above program of the recursive method call by the figure given below:

![](bbox=[0.26, 0.385, 0.85, 0.875])