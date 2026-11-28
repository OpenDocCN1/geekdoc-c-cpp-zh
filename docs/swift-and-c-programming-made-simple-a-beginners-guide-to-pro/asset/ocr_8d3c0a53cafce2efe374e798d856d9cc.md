```
bool isNotEqual = (a != b); // Not equal to
bool isGreaterThan = (a > b); // Greater than
bool isLessThan = (a < b); // Less than
bool isGreaterThanOrEqual = (a >= b); // Greater than or
equal to
bool isLessThanOrEqual = (a <= b); // Less than or
equal to
```

```
std::cout << "Is equal: " << isEqual << std::endl;
std::cout << "Is not equal: " << isNotEqual << std::endl;
std::cout << "Is greater than: " << isGreaterThan << <
std::endl;
std::cout << "Is less than: " << isLessThan << std::endl;
std::cout << "Is greater than or equal to: " <<
isGreaterThanOrEqual << std::endl;
std::cout << "Is less than or equal to: " <<
isLessThanOrEqual << std::endl;
```

```
return 0;
}
...
```

In the above code, the variables `a` and `b` hold the values 5 and 10, respectively. The relational operators are used to compare these values and assign the results to boolean variables. The boolean values are then displayed using `std::cout`.