# # Older Form of Type Casting

The use of `static_cast<double>`, as we discussed in the previous section, is the preferred way to perform a type cast. However, older versions of C++ used a different notation for type casting. This older notation simply uses the type name as if it were a function name, so `double(9)` returns 9.0. Thus, if `candy_per_person` is a variable of type `double`, and if both `total_candy` and `number_of_people` are variables of type `int`, then the following two assignment statements are equivalent:

```
candy_per_person = static_cast<double>(total_candy)/number_of_people;
```

and

```
candy_per_person = double(total_candy)/number_of_people;
```

Although `static_cast<double>(total_candy)` and `double(total_candy)` are more or less equivalent, you should use the `static_cast<double>` form, since the form `double(total_candy)` may be discontinued in later versions of C++.

# ## PITFALL Integer Division Drops the Fractional Part

In integer division, such as computing 11/2, it is easy to forget that 11/2 gives 5, not 5.5. The result is the next-lower integer. For example,

```
double d;
d = 11/2;
```

Here, the division is done using integer divide; the result of the division is 5, which is converted to `double`, then assigned to `d`. The fractional part is not generated. Observe that the fact that `d` is of type `double` does not change the division result. The variable `d` receives the value 5.0, not 5.5.

# ## SELF-TEST EXERCISES

1. Determine the value of each of the following arithmetic expressions.

| sqrt(16.0) | sqrt(16) | pow(2.0, 3.0) |
|---|---|---|
| pow(2, 3) | pow(2.0, 3) | pow(1.1, 2) |
| abs(3) | abs(-3) | abs(0) |
| fabs(-3.0) | fabs(-3.5) | fabs(3.5) |
| ceil(5.1) | ceil(5.8) | floor(5.1) |
| floor(5.8) | pow(3.0, 2)/2.0 | pow(3.0, 2)/2 |
| 7/abs(-2) | (7 + sqrt(4.0))/3.0 | sqrt(pow(3, 2)) |