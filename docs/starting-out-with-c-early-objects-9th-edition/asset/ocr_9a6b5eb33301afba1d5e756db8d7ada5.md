# Program 4-5 (continued)

```
18
19     return 0;
20 }
```

# Program Output

```
result = 4
result DOES NOT equal 4!
```

Typically, the value in result will be a number just short of 4, like 3.999996. To prevent errors like this, it is wise to stick with greater-than and less-than comparisons when using floating-point numbers. For example, instead of testing if the result equals 4.0, you could test to see if it is very close to 4.0. Program 4-6 demonstrates this technique.

# Program 4-6

```
1 // This program demonstrates how to safely test a floating-point number
2 // to see if it is, for all practical purposes, equal to some value.
3 #include <iostream>
4 #include <cmath>
5 using namespace std;
6
7 int main()
8 {
9    double result = .666667 * 6.0;
10
11   // 2/3 of 6 should be 4 and, if you print result, 4 is displayed.
12   cout << "result = " << result << endl;
13
14   // However, internally result is NOT precisely equal to 4.
15   // So test to see if it is "close" to 4.
16   if (abs(result - 4.0 < .0001))
17      cout << "result DOES equal 4!" << endl;
18   else
19      cout << "result DOES NOT equal 4!" << endl;
20
21   return 0;
22 }
```

# Program Output

```
result = 4
result DOES equal 4!
```

Line 16 of the program uses the abs function introduced in Chapter 3. Recall that it returns the absolute value of the argument. By using it, we ensure that the test condition will be true if the difference between result and 4.0 is less than .0001, regardless of whether result is just a tiny bit smaller or a tiny bit larger than .0001.