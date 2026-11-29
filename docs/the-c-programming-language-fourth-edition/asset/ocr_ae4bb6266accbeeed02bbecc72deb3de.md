# 12.1.6.2 Conditional Evaluation

ptg10564057

A branch of a conditional expression that is not taken in a constexpr function is not evaluated. This implies that a branch not taken can require run-time evaluation. For example: constexpr int check(int i)

```
{
return (low<=i && i<high) ? i : throw out_of_range e();
}
```

```
constexpr int low = 0;
```

```
constexpr int high = 99;
```

```
// ...
```

```
constexpr int val = check(f(x,y,z));
```

You might imagine low and high to be configuration parameters that are known at compile time, but not at design time, and that f(x,y,z) computes some implementation-dependent value.

# 314 Functions

# Chapter

# 12

# 12.1.7 [[noreturn]] Functions

A construct [[...]] is called an attribute and can be placed just about anywhere in the C++ syntax.

In general, an attribute specifies some implementation-dependent property about the syntactic entity that precedes it. In addition, an attribute can be