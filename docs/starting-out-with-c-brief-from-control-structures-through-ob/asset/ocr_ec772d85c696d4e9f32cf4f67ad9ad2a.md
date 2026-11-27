Table 4-3 (Assume x is 10 and y is 7.)

| Expression | Value |
| --- | --- |
| x < y | False, because x is not less than y. |
| x > y | True, because x is greater than y. |
| x >= y | True, because x is greater than or equal to y. |
| x <= y | False, because x is not less than or equal to y. |
| y != x | True, because y is not equal to x. |

# What Is Truth?

The question “what is truth?” is one you would expect to find in a philosophy book, not a C++ programming text. It’s a good question for us to consider, though. If a relational expression can be either true or false, how are those values represented internally in a program? How does a computer store true in memory? How does it store false?

As you saw in Program 2-16, those two abstract states are converted to numbers. In C++, relational expressions represent true states with the number 1 and false states with the number 0.

> NOTE: As you will see later in this chapter, 1 is not the only value regarded as true.

To illustrate this more fully, look at Program 4-1.

```
Program 4-1

1 // This program displays the values of true and false states.
2 #include <iostream>
3 using namespace std;
4
5 int main()
6 {
7     bool trueValue, falseValue;
8     int x = 5, y = 10;
9
10    trueValue = x < y;
11    falseValue = y == x;
12
13    cout << "True is " << trueValue << endl;
14    cout << "False is " << falseValue << endl;
15    return 0;
16 }
```

```
Program Output

True is 1
False is 0
```