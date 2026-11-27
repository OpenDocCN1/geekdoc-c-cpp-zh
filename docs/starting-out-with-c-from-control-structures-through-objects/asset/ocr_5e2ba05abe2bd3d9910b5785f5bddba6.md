# Program 3-26 (with hand trace chart filled)

```
1 // This program asks for three numbers, then
2 // displays the average of the numbers.
3 #include <iostream>
4 using namespace std;
5
6 int main()
7 {
8 double num1, num2, num3, avg;
9
10 cout << "Enter the first number: ";
11 cin >> num1;
12
13 cout << "Enter the second number: ";
14 cin >> num2;
15
16 cout << "Enter the third number: ";
17 cin >> num3;
18
19 avg = num1 + num2 + num3 / 3;
20
21 cout << "The average is " << avg << endl;
22
23 return 0;
24 }
```

| num1 | num2 | num3 | avg |
| :--- | :--- | :--- | :--- |
| ? | ? | ? | ? |
| ? | ? | ? | ? |
| 10 | ? | ? | ? |
| 10 | ? | ? | ? |
| 10 | 20 | ? | ? |
| 10 | 20 | ? | ? |
| 10 | 20 | 30 | ? |
| 10 | 20 | 30 | 40 |
| 10 | 20 | 30 | 40 |

Do you see the error? By examining the statement that performs the math operation in line 14, we find a mistake. The division operation takes place before the addition operations, so we must rewrite that statement as

avg = (num1 + num2 + num3) / 3;

Hand tracing is a simple process that focuses your attention on each statement in a program. Often this helps you locate errors that are not obvious.

# 3.11 Focus on Problem Solving: A Case Study

General Crates, Inc. builds custom-designed wooden crates. With materials and labor, it costs GCI $0.23 per cubic foot to build a crate. In turn, they charge their customers $0.50 per cubic foot for the crate. You have been asked to write a program that calculates the volume (in cubic feet), cost, customer price, and profit of any crate GCI builds.