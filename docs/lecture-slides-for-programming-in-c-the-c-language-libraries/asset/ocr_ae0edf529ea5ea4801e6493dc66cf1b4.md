# consider iterative algorithm for computing nth Fibonacci number:

```
unsigned long long fibonacci(unsigned int n) {
    unsigned long long a[3] = {1, 1, 1};
    for (int i = 3; i <= n; ++i) {
        a[0] = a[1];
        a[1] = a[2];
        a[2] = a[0] + a[1];
    }
    return a[2];
}
```

# total time cost per line:

| Line | Total Time Cost |
| :--- | :--- |
| 2 | \(c_1\) |
| 3 | \((n-2)c_{3,1} + c_{3,2}\) |
| 4 | \((n-2)c_4\) |
| 5 | \((n-2)c_5\) |
| 6 | \((n-2)c_6\) |
| 8 | \(c_8\) |

asymptotic time complexity is \(a_1n + a_2 = \Theta(n)\)