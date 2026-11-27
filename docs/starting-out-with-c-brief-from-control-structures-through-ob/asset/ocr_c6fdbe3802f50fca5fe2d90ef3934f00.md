Write a statement that calculates the cosecant of the angle stored in the variable a, and stores it in the variable y.

# # 3.12 Focus on Debugging: Hand Tracing a Program

Hand tracing is a debugging process where you pretend that you are the computer executing a program. You step through each of the program’s statements one by one. As you look at a statement, you record the contents that each variable will have after the statement executes. This process is often helpful in finding mathematical mistakes and other logic errors.

To hand trace a program you construct a chart with a column for each variable. The rows in the chart correspond to the lines in the program. For example, Program 3-27 is shown with a hand trace chart. The program uses the following four variables: num1, num2, num3, and avg. Notice that the hand trace chart has a column for each variable and a row for each line of code in function main.

# **Program 3-27**

```
1 // This program asks for three numbers, then
2 // displays the average of the numbers.
3 #include <iostream>
4 using namespace std;
5
6 int main()
7 {
8 double num1, num2, num3, avg;
9 cout << "Enter the first number: ";
10 cin >> num1;
11 cout << "Enter the second number: ";
12 cin >> num2;
13 cout << "Enter the third number: ";
14 cin >> num3;
15 avg = num1 + num2 + num3 / 3;
16 cout << "The average is " << avg << endl;
17 return 0;
18 }
```

| num1 | num2 | num3 | avg |
|------|------|------|-----|
|      |      |      |     |
|      |      |      |     |
|      |      |      |     |
|      |      |      |     |
|      |      |      |     |
|      |      |      |     |
|      |      |      |     |
|      |      |      |     |
|      |      |      |     |
|      |      |      |     |

This program, which asks the user to enter three numbers and then displays the average of the numbers, has a bug. It does not display the correct average. The output of a sample session with the program follows.