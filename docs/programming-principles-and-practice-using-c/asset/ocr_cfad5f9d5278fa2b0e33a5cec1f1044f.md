We get

![](bbox=[0.135, 0.125, 0.785, 0.245])

Using +, -, +=, and -= to move pointers around is called pointer arithmetic. Obviously, if we do that, we have to take great care to ensure that the result is not a pointer to memory outside the array:

```
```
p += 1000;        // insane: p points into an array with just 10 elements
double d = *p;    // illegal: probably a bad value
*p = 12.34;       // (definitely an unpredictable value)
*p = 12.34;       // illegal: probably scrambles some unknown data
```
```

Unfortunately, not all bad bugs involving pointer arithmetic are that easy to spot. The best policy is usually simply to avoid pointer arithmetic.

The most common use of pointer arithmetic is incrementing a pointer (using ++) to point to the next element and decrementing a pointer (using --) to point to the previous element. For example, we could print the value of ad's elements like this:

```
```
for (double* p = &ad[0]; p<&ad[10]; ++p) cout << *p << '\n';
```
```

Or backward:

```
```
for (double* p = &ad[9]; p>=&ad[0]; --p) cout << *p << '\n';
```
```

This use of pointer arithmetic is not uncommon. However, we find the last ("backward") example quite easy to get wrong. Why `&ad[9]` and not `&ad[10]`? Why `>=` and not `>`? These examples could equally well (and equally efficiently) be done using subscripting. Such examples could be done equally well using subscripting into a vector, which is more easily range checked.

Note that most real-world uses of pointer arithmetic involve a pointer passed as a function argument. In that case, the compiler doesn't have a clue how many elements are in the array pointed into: you are on your own. That is a situation we prefer to stay away from whenever we can.

Why does C++ have (allow) pointer arithmetic at all? It can be such a bother and doesn't provide anything new once we have subscripting. For example: