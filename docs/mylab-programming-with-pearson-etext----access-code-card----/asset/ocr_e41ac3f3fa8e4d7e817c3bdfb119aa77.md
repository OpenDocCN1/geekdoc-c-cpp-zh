| Operator | Called | Sample expression | Explanation |
| :--- | :--- | :--- | :--- |
| -- | predecrement | --b | Decrement b by 1, then use the new value of b in the expression in which b resides. |
| -- | postdecrement | b-- | Use the current value of b in the expression in which b resides, then decrement b by 1. |

Fig. 4.18 | Increment and decrement operators. (Part 2 of 2).

Using the prefix increment (or decrement) operator to add (or subtract) 1 from a variable is known as preincrementing (or predecrementing) the variable. Preincrementing (or predecrementing) causes the variable to be incremented (decremented) by 1, then the new value of the variable is used in the expression in which it appears. Using the postfix increment (or decrement) operator to add (or subtract) 1 from a variable is known as postincrementing (or postdecrementing) the variable. Postincrementing (or postdecrementing) causes the current value of the variable to be used in the expression in which it appears, then the variable's value is incremented (decremented) by 1.

> **Good Programming Practice 4.4**
> Unlike binary operators, the unary increment and decrement operators should be placed next to their operands, with no intervening spaces.

Figure 4.19 demonstrates the difference between the prefix increment and postfix increment operators of the ++ increment operator. The decrement operator (--) works similarly.

```
```cpp
1 // Fig. 4.19: fig04_19.cpp
2 // Preincrementing and postincrementing.
3 #include <iostream>
4 using namespace std;
5
6 int main()
7 {
8 // demonstrate postincrement
9 int c = 5; // assign 5 to c
10 cout << c << endl; // print 5
11 cout << c++ << endl; // print 5 then postincrement
12 cout << c << endl; // print 6
13
14 cout << endl; // skip a line
15
16 // demonstrate preincrement
17 c = 5; // assign 5 to c
18 cout << c << endl; // print 5
19 cout << ++c << endl; // preincrement then print 6
20 cout << c << endl; // print 6
21 } // end main
```
```

Fig. 4.19 | Preincrementing and postincrementing. (Part 1 of 2).