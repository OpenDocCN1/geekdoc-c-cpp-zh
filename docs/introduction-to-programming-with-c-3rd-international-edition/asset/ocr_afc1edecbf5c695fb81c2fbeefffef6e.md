# relational operator

# arithmetic operator

# subscript operator []

# postfix ++

# type conversion

```
5 int main()
6 {
7     // Create and initialize two rational numbers r1 and r2.
8
9     Rational r1(4, 2);
10    Rational r2(2, 3);
11
12    // Test relational operators
13    cout << << r1 << " < " << r2 << " is " <<
14        (r1 < r2 ? "true" : "false") << endl;
15    cout << << r1 << " <= " << r2 << " is " <<
16        (r1 <= r2 ? "true" : "false") << endl;
17    cout << << r1 << " == " << r2 << " is " <<
18        (r1 == r2 ? "true" : "false") << endl;
19    cout << << r1 << " != " << r2 << " is " <<
20        (r1 != r2 ? "true" : "false") << endl;
21
22    // Test toString, add, subtract, multiply, and divide operators
23    cout << << r1 << " + " << r2 << " = " << r1 + r2 << endl;
24    cout << << r1 << " - " << r2 << " = " << r1 - r2 << endl;
25    cout << << r1 << " * " << r2 << " = " << r1 * r2 << endl;
26    cout << << r1 << " / " << r2 << " = " << r1 / r2 << endl;
27
28    // Test augmented operators
29    Rational r3(1, 2);
30    r3 += r1;
31    cout << "r3 is " << r3 << endl;
32
33    // Test function operator []
34    Rational r4(1, 2);
35    r4[0] = 3; r4[1] = 4;
36    cout << "r4 is " << r4 << endl;
37
38    // Test function operators for prefix ++ and --
39    r3 = r4++;
40    cout << "r3 is " << r3 << endl;
41    cout << "r4 is " << r4 << endl;
42
43    // Test function operator for conversion
44    cout << "1 + " << r4 << " is " << (1 + r4) << endl;
45
46    return 0;
47 }
```

![](bbox=[0.21, 0.71, 0.24, 0.74])

```
2 > 2/3 is true
2 < 2/3 is false
2 == 2/3 is false
2 != 2/3 is true
2 + 2/3 = 8/3
2 - 2/3 = 4/3
2 * 2/3 = 4/3
2 / 2/3 = 3
r3 is 5/2
r4 is 3/4
r3 is 3/4
r4 is 7/4
1 + 7/4 is 11/4
```