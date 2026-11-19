```
```cpp
int main()
{
    // Create and initialize two rational numbers r1 and r2.
    Rational r1(4, 2);
    Rational r2(2, 3);

    // Test relational operators
    cout << "r1 == r1 \"" << (r1 == r1 ? "true" : "false") << endl;
    cout << "(r1 == r2) ? \"true\" : \"false\" is " << endl;
    cout << "(r1 != r2) ? \"true\" : \"false\" is " << endl;
    cout << "(r1 < r2) ? \"true\" : \"false\" is " << endl;
    cout << "(r1 > r2) ? \"true\" : \"false\" is " << endl;
    cout << "(r1 <= r1) ? \"true\" : \"false\" is " << endl;
    cout << "(r1 == r2) ? \"true\" : \"false\" is " << endl;
    cout << "(r1 != r1) ? \"true\" : \"false\" is " << endl;
    cout << "(r1 <= r2) ? \"true\" : \"false\" is " << endl;

    // Test toString, add, subtract, multiply, and divide operators
    cout << r1 << " + " << r2 << " = " << r1 + r2 << endl;
    cout << r1 << " - " << r2 << " = " << r1 - r2 << endl;
    cout << r1 << " * " << r2 << " = " << r1 * r2 << endl;
    cout << r1 << " / " << r2 << " = " << r1 / r2 << endl;

    // Test augmented operators
    Rational r3(1, 2);
    r3 += r1;
    cout << "r3 is " << r3 << endl;

    // Test function operator []
    Rational r4(1, 2);
    r4[0] = 3; r4[1] = 4;
    cout << "r4 is " << r4 << endl;

    // Test postfix operators for prefix ++ and --
    r3 = r4++;
    cout << "r3 is " << r3 << endl;
    cout << "r4 is " << r4 << endl;

    // Test function operator for conversion
    cout << "1 + " << r4 << " is " << (1 + r4) << endl;

    return 0;
}
```
```

![](bbox=[0.2, 0.71, 0.24, 0.76])

```
```
2 > 2/3 is true
2 < 2/3 is false
2 == 2/3 is false
2 != 2/3 is true
2 += 2/3 = 8/3
2 - 2/3 = 4/3
2 * 2/3 = 4/3
2 / 2/3 = 3
r3 is 5/2
r4 is 3/4
r3 is 3/4
r4 is 7/4
1 + 7/4 is 11/4
```
```