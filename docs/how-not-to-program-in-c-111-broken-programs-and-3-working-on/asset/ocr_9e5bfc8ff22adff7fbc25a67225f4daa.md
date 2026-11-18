This expands to

```
((++number) * (++number))
```

This increments number twice, instead of once as the programmer intended. What's worse, the compiler can make some decisions as to the order in which the various operations are done; therefore, the result of this expression is compiler-dependent.

# **Avoidance 32**: Use inline functions instead of parameterized macros.

# **Avoidance 33**: Put ++ and - on lines by themselves.

# **Answer 89**: The optimizer knows that although the subroutine computes the value of result, it does nothing with it. So the program will work the same whether or not result is computed. Thus, the optimizer takes a look at the loop:

```
20   for (i = 0; i < 1863; ++i)
21   {
22       result = factor1 * factor2;
23   }
```

is optimized down:

```
20   for (i = 0; i < 1863; ++i)
21   {
22       /* Do nothing */;
23   }
```

Of course we don't need to do nothing 1,863 times, so this is optimized down to:

```
20   /* No loop needed */
21   {
22       /* Do nothing */;
23   }
```

This is about as optimized as you can get. The way to keep the optimizer from doing this to us is to declare the variable result is volatile. Program 110 shows what happens when you add this fix.

# **Answer 90**: C++ uses zero-based indexing. So for array [5] the valid elements are:

```
array[0], array[1], array[2], array[3], array[4]
```

The programmer, however, uses the elements 1-5. There is no array [5], so the program modifies random memory, causing the memory corruption.

That's why most C++ programs don't use statements like:

```
for (i = 1; i <= 5; ++i) {
```

Instead they count using: