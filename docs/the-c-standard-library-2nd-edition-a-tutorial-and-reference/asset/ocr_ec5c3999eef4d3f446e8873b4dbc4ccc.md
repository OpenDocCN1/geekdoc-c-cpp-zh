In addition, you can compare two ratio types with ratio_equal, ratio_not_equal, ratio_less, ratio_less_equal, ratio_greater, or ratio_greater_equal. As with type traits, the resulting type is derived from true_type or false_type (see Section 5.4.2, page 125), so its member value yields true or false.

```
ratio_equal<ratio<5,3>,ratio<25,15>>::value // yields true
```

As written, class ratio catches all errors, such as divide by zero and overflow, at compile time. For example,

```
ratio_multiply<ratio<1,numeric_limits<long long>::max()>, ratio<1,2>>::type
```

won't compile, because 1/max times 1/2 results in an overflow, with the resulting value of the denominator exceeding the limit of its type.

Similarly, the following expression won't compile, because this is a division by zero:

```
ratio_divide<fiveThirds,zero>::type
```

Note, however, that the following expression will compile because the invalid value is detected when member type, num, or den are evaluated:

```
ratio_divide<fiveThirds,zero>
```

| Name | Unit |
|---|---|
| yocto | 1,000,000,000,000,000,000,000,000,000 (optional) |
| zepto | 1,000,000,000,000,000,000,000,000 (optional) |
| atto | 1,000,000,000,000,000,000,000 |
| femto | 1,000,000,000,000,000,000 |
| pico | 1,000,000,000,000,000 |
| nano | 1,000,000,000 |
| micro | 1,000,000 |
| milli | 1,000 |
| centi | 100 |
| deci | 10 |
| deca | 10 |
| hecto | 100 |
| kilo | 1,000 |
| mega | 1,000,000 |
| giga | 1,000,000,000 |
| tera | 1,000,000,000,000 |
| peta | 1,000,000,000,000,000 |
| exa | 1,000,000,000,000,000,000 |
| zetta | 1,000,000,000,000,000,000,000,000 (optional) |
| yotta | 1,000,000,000,000,000,000,000,000,000 (optional) |

# Table 5.20. Predefined ratio Units