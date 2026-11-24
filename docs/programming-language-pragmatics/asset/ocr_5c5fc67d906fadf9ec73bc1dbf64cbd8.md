```
```c
int gcd(int a, int b) {
    /* assume a, b > 0 */
    while (a != b) {
        if (a > b) a = a-b;
        else b = b-a;
    }
    return a;
}
```
```

# Tail Recursion

It is sometimes argued that iteration is more efficient than recursion. It is more accurate to say that _naive implementation_ of iteration is usually more efficient than naive implementation of recursion. In the examples above, the iterative implementations of summation and greatest divisors will be more efficient than the recursive implementations if the latter make real subroutine calls that allocate space on a run-time stack for local variables and bookkeeping information. An "optimizing" compiler, however, particularly one designed for a functional language, will often be able to generate excellent code for recursive functions. It is particularly likely to do so for _tail-recursive_ functions such as `gcd` above. A tail-recursive function is one in which additional computation never follows a recursive call: the return value is simply whatever the recursive call returns. For such functions, dynamically allocated stack space is unnecessary: the compiler can _reuse_ the space belonging to the current iteration when it makes the recursive call. In effect, a good compiler will recast the recursive `gcd` function above as follows.

# EXAMPLE 6.83
Iterative implementation of tail recursion

```
```c
int gcd(int a, int b) {
    /* assume a, b > 0 */
    start:
        if (a == b) return a;
        else if (a > b) {
            a = a-b; goto start;
        } else {
            b = b-a; goto start;
        }
}
```
```

Even for functions that are not tail-recursive, automatic, often simple transformations can produce tail-recursive code. The general case of the transformation employs conversion to what is known as _continuation-passing style_ [FWH01, Chaps. 7-8]. In effect, a recursive function can always avoid doing any work after returning from a recursive call by passing that work into the recursive call, in the form of a continuation.

# EXAMPLE 6.84
By-hand creation of tail-recursive code

Some specific transformations (not based on continuation passing) are often employed by skilled users of functional languages. Consider, for example, the recursive summation function above, written here in Scheme: