# Program 4-4 (continued)

```
21 else
22 {
23 cout << "Division by zero is not possible.\n";
24 cout << "Please run the program again and enter "
25 << "a number other than zero.\n";
26 }
27 return 0;
28 }
```

# Program Output with Example Input Shown in Bold

Enter two numbers: 10 0[Enter]
Division by zero is not possible.
Please run the program again and enter a number other than zero.

Notice how line 15 of Program 4-4 tests the value of num2. If the user enters anything other than zero, the lines controlled by the if are executed, allowing the division to be performed and the result to be displayed. But if the user enters a zero for num2, the lines controlled by the else are executed instead, causing an error message to be displayed. Notice also the braces on lines 22 and 26. As with the if part of an if construct, if you wish to execute more than one statement in the else part, these statements must be placed inside a set of braces. Otherwise the else only controls a single statement.

# Comparing Floating-Point Numbers

Testing floating-point numbers for equality can sometimes give erroneous results. Because of a lack of precision or round-off errors, a number that should be mathematically equal to another might not be. In Program 4-5, the number 6 is multiplied by 0.666667, a decimal version of 2/3. Of course, 6 times 2/3 is 4. The program, however, disagrees.

# Program 4-5

```
1 // This program demonstrates how a lack of precision in
2 // floating-point numbers can make equality comparisons unreliable.
3 #include <iostream>
4 using namespace std;
5
6 int main()
7 {
8 double result = .666667 * 6.0;
9
10 // 2/3 of 6 should be 4 and, if you print result, 4 is displayed.
11 cout << "result = " << result << endl;
12
13 // However, internally result is NOT precisely equal to 4.
14 if (result == 4.0)
15 cout << "result DOES equal 4!" << endl;
16 else
17 cout << "result DOES NOT equal 4!" << endl;
18
19 return 0;
20 }
```