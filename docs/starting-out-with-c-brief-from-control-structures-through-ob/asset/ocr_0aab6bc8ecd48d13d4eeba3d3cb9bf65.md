# Figure 5-12 Logic for calculating a running total

![](bbox=[0.105, 0.125, 0.895, 0.485])

When the loop finishes, the accumulator will contain the total of the numbers that were read by the loop. Notice that the first step in the flowchart is to set the accumulator variable to 0. This is a critical step. Each time the loop reads a number, it adds it to the accumulator. If the accumulator starts with any value other than 0, it will not contain the correct total when the loop finishes.

Let's look at a program that calculates a running total. Program 5-12 calculates a company's total sales over a period of time by taking daily sales figures as input and calculating a running total of them as they are gathered

# Program 5-12

```
1 // This program takes daily sales figures over a period of time
2 // and calculates their total.
3 #include <iostream>
4 #include <iomanip>
5 using namespace std;
6
7 int main()
8 {
9    int days; // Number of days
10   double total = 0.0; // Accumulator, initialized with 0
11
12   // Get the number of days.
13   cout << "For how many days do you have sales figures? "; (program continues)
```