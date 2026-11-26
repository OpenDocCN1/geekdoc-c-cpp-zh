```
28: }
```

# Output

```
k1 is 273 Kelvin
k2 is 273 Kelvin
```

# Analysis

Lines 21 and 22 initialize two instances of `temperatures`: one using a user-defined literal `_F` to declare an initial value in Fahrenheit and the other using a user-defined literal to declare an initial value in Celsius (formerly called Centigrade). The two literals are defined in Lines 9 through 17 and do the work of converting the respective units into Kelvin and returning an instance of `Temperature`. Note that `k2` has intentionally been initialized to `0.0_C` and not to `0_C` because the literal `_C` has been defined (and is required) to take a `long double` as input value, and `0` would be interpreted as an integer.

# Operators That Cannot Be Overloaded

C++ gives you a lot of flexibility in customizing the behavior of operators and making your classes easy to use. However, it does not allow you to change or alter the behavior of some operators that are expected to perform consistently. The operators that cannot be redefined are shown in Table 12.3.

# Table 12.3 Operators That Cannot Be Overloaded or Redefined

| Operator | Description |
|---|---|
| . | Member selection |
| .* | Pointer-to-member selection |
| :: | Scope resolution |
| ? : | Conditional ternary operator |
| sizeof | Gets the size of an object/class type |