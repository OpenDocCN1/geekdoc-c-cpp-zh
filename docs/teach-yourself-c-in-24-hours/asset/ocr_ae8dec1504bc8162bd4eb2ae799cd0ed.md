# TABLE 4.2 The Relational Operators

| Name | Operator | Sample | Evaluates |
| :--- | :--- | :--- | :--- |
| Equals | == | 100 == 50; | false |
| | | 50 == 50; | true |
| Not equal | != | 100 != 50; | true |
| | | 50 != 50; | false |
| Greater than | > | 100 > 50; | true |
| | | 50 > 50; | false |
| Greater than or equals | >= | 100 >= 50; | true |
| | | 50 >= 50; | true |
| Less than | < | 100 < 50; | false |
| | | 50 < 50; | false |
| Less than or equals | <= | 100 <= 50; | false |
| | | 50 <= 50; | true |

If you have integer variables called myAge and yourAge, the expression myAge == yourAge determines whether they are equal. The following statement uses this expression:

```
std::cout << (myAge == yourAge) << '\n';
```

This statement displays 1 if they are equal and 0 if unequal.

> Many novice C++ programmers confuse the assignment operator = with the equality operator ==, which can introduce bugs into a program that are difficult to spot. The compiler might give you a warning when you use the assignment operator in situations where the equality operator makes more sense, but it sometimes won't be detected until the program does not perform as intended.