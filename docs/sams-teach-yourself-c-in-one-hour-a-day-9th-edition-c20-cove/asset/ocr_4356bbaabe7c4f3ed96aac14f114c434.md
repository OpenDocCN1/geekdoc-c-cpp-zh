you proceed to take action. The equality operators == (operands are equal) and != (operands are unequal) help you with exactly that.

The result of an equality check is a bool—that is, true or false:

```
int personAge = 20;
bool checkEquality = (personAge == 20); // true
bool checkInequality = (personAge != 100); // true

bool checkEqualityAgain = (personAge == 200); // false
bool checkInequalityAgain = (personAge != 20); // false
```

# Relational Operators

In addition to equality checks, you might want to check for inequality of a certain variable against a value. To assist you with that, C++ includes relational operators (see Table 5.1).

# Table 5.1 Relational Operators