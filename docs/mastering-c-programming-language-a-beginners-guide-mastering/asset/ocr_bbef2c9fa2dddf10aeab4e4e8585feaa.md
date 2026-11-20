```
P onePlus(1);
assert(onePlus(2) == 3);
P twoPlus(2);
assert(twoPlus(2) == 4);
return 0;
}
```

As you can see, it seems to be a call to a standard function from the caller's perspective.

What does it seem like from the machine's perspective?

Because a functor is an object, it contains variables and functions for its members. The basic operation is as follows:

```
int one_plus(const int val)
{
    return val + 1;
}
```

# Lambdas vs. Functors

Why do we need lambdas if we already have a functor that is sometimes better than a regular function?

Lambda makes it easier to write a functor. It's syntactic sugar for a functor with no name. It lowers the amount of boilerplate code that must be written in a functor.

# **Example:**

```
auto p = [data=1](const int val)
{
    return val + data;
};

assert(p(2) == 3);
```