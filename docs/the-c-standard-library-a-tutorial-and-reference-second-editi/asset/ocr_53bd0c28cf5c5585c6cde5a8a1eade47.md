```
typedef ratio<25,15> AlsoFiveThirds;
cout << AlsoFiveThirds::num << "/" << AlsoFiveThirds::den << endl;

ratio<44,2> one;
cout << one.num << "/" << one.den << endl;

ratio<0> zero;
cout << zero.num << "/" << zero.den << endl;

typedef ratio<7,-3> Neg;
cout << Neg::num << "/" << Neg::den << endl;
}
```

The program has the following output:

```
5/3
5/3
1/1
0/1
-7/3
```

Table 5.19 lists the compile-time operations defined for ratio types. The four basic arithmetic compile-time operations +, -, *, and / are defined as ratio_add, ratio_subtract, ratio_multiply, and ratio_divide. The resulting type is a ratio<>, so the static member type yields the corresponding type. For example, the following expression yields std::ratio<13,21> (computed as 5/21 + 2/7):

```
std::ratio_add<std::ratio<2,7>, std::ratio<2,6>>::type
```

| Operation | Meaning | Result |
|---|---|---|
| ratio_add | Reduced sum of ratios | ratio<> |
| ratio_subtract | Reduced difference of ratios | ratio<> |
| ratio_multiply | Reduced product of ratios | ratio<> |
| ratio_divide | Reduced quotient of ratios | ratio<> |
| ratio_equal | Checks for == | true_type or false_type |
| ratio_not_equal | Checks for != | true_type or false_type |
| ratio_less | Checks for < | true_type or false_type |
| ratio_less_equal | Checks for <= | true_type or false_type |
| ratio_greater | Checks for > | true_type or false_type |
| ratio_greater_equal | Checks for >= | true_type or false_type |

Table 5.19. Operations of ratio<> Types