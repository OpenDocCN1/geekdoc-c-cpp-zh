
int x, y;
for ( x = 1, y = 1; x <= 5; x++)
{
    cout << x << " plus " << y
         << " equals " << (x + y)
         << endl;
}

This loop's initialization expression is

```
x = 1, y = 1
```

This initializes two variables, x and y. The output produced by this loop is

```
1 plus 1 equals 2
2 plus 1 equals 3
3 plus 1 equals 4
4 plus 1 equals 5
5 plus 1 equals 6
```

We can further modify the loop to execute two statements in the update expression. Here is an example:

```
int x, y;
for ( x = 1, y = 1; x <= 5; x++, y++)
{
    cout << x << " plus " << y
         << " equals " << (x + y)
         << endl;
}
```

The loop's update expression is

```
x++, y++
```

This update expression increments both the x and y variables. The output produced by this loop is

```
1 plus 1 equals 2
2 plus 2 equals 4
3 plus 3 equals 6
4 plus 4 equals 8
5 plus 5 equals 10
```

Connecting multiple statements with commas works well in the initialization and update expressions, but do not try to connect multiple expressions this way in the test expression. If you wish to combine multiple expressions in the test expression, you must use the && or || operators.

## Omitting the for Loop's Expressions

The initialization expression may be omitted from inside the for loop's parentheses if it has already been performed or no initialization is needed. Here is an example of the loop in Program 5-10 with the initialization being performed prior to the loop:

```
int num = 1;
for ( ; num <= maxValue; num++)
    cout << num << "\t" << (num * num) << endl;
```

You may also omit the update expression if it is being performed elsewhere in the loop or if none is needed. Although this type of code is not recommended, the following `for` loop works just like a while loop:

```
int num = 1;
for ( ; num <= maxValue; )
{
    cout << num << "\t\t" << (num * num) << endl;
    num++;
}
```

You can even go so far as to omit all three expressions from the `for` loop's parentheses. Be warned, however, that if you leave out the test expression, the loop has no built-in way of terminating. Here is an example:

```
for ( ; ; )
    cout << "Hello World!\n";
```

Because this loop has no way of stopping, it will display "Hello World!\n" forever (or until something interrupts the program).

![](img/cb50af9c16179642c9b2f83307a76847_282_0.png)

## In the Spotlight:

### Designing a Count-Controlled Loop with the for Statement

Your friend Amanda just inherited a European sports car from her uncle. Amanda lives in the United States, and she is afraid she will get a speeding ticket because her car's speedometer indicates kilometers per hour. She has asked you to write a program that displays a table of speeds in kilometers per hour with their values converted to miles per hour. The formula for converting kilometers per hour to miles per hour is:

MPH = KPH * 0.6214

In the formula, MPH is the speed in miles per hour and KPH is the speed in kilometers per hour.

The table that your program displays should show speeds from 60 kilometers per hour through 130 kilometers per hour, in increments of 10, along with their values converted to miles per hour. The table should look something like this:

| KPH | MPH |
|---|---|
| 60 | 37.3 |
| 70 | 43.5 |
| 80 | 49.7 |
| etc... | |
| 130 | 80.8 |

After thinking about this table of values, you decide that you will write a `for` loop that uses a counter variable to hold the kilometer-per-hour speeds. The counter's starting value will be 60, its ending value will be 130, and you will add 10 to the counter variable after each iteration. Inside the loop you will use the counter variable to calculate a speed in miles-per-hour. Program 5-11 shows the code.

## Program 5-11

```
1 // This program converts the speeds 60 kph through
2 // 130 kph (in 10 kph increments) to mph.
3
4 //#include <iostream>
5 #include <iostream>
6 using namespace std;
7
8 int main()
9 {
10 // Constants for the speeds
11 const int START_KPH = 60, // Starting speed
12 END_KPH = 130, // Ending speed
13 INCREMENT = 10; // Speed increment
14
15 // Constant for the conversion factor
16 const double CONVERSION_FACTOR = 0.6214;
17
18 // Variables
19 int kph; // To hold speeds in kph
20 double mph; // To hold speeds in mph
21
22 // Set the numeric output formatting.
23 cout << fixed << showpoint << setprecision(1);
24
25 // Display the table headings.
26 cout << "KPH\tMPH\n";
27 cout << "----------------\n";
28
29 // Display the speeds.
30 for (kph = START_KPH; kph <= END_KPH; kph += INCREMENT)
31 {
32 // Calculate mph
33 mph = kph * CONVERSION_FACTOR;
34
35 // Display the speeds in kph and mph.
36 cout << kph << "\t" << mph << endl;
37 }
38
39 return 0;
40 }
```

## Program Output

| KPH | MPH |
|-----|-----|
| 60 | 37.3 |
| 70 | 43.5 |
| 80 | 49.7 |
| 90 | 55.9 |
| 100 | 62.1 |
| 110 | 68.4 |
| 120 | 74.6 |
| 130 | 80.8 |

## Checkpoint

myprogramminglab www.myprogramminglab.com

- 5.6 Name the three expressions that appear inside the parentheses in the `for` loop’s header.
- 5.7 You want to write a `for` loop that displays “I love to program” 50 times. Assume that you will use a counter variable named count.
  - A) What initialization expression will you use?
  - B) What test expression will you use?
  - C) What update expression will you use?
  - D) Write the loop.
- 5.8 What will the following program segments display?
  - A) `for (int count = 0; count < 6; count++) cout << (count + count);`
  - B) `for (int value = -5; value < 5; value++) cout << value;`
  - C) `int x; for (x = 5; x <= 14; x += 3) cout << x << endl; cout << x << endl;`
- 5.9 Write a `for` loop that displays your name 10 times.
- 5.10 Write a `for` loop that displays all of the odd numbers, 1 through 49.
- 5.11 Write a `for` loop that displays every fifth number, zero through 100.

## 5.7 Keeping a Running Total

**CONCEPT:** A **running total** is a sum of numbers that accumulates with each iteration of a loop. The variable used to keep the running total is called an **accumulator**.

Many programming tasks require you to calculate the total of a series of numbers. For example, suppose you are writing a program that calculates a business’s total sales for a week. The program would read the sales for each day as input and calculate the total of those numbers.

Programs that calculate the total of a series of numbers typically use two elements:

- A loop that reads each number in the series.
- A variable that accumulates the total of the numbers as they are read.

The variable that is used to accumulate the total of the numbers is called an **accumulator**. It is often said that the loop keeps a *running total* because it accumulates the total as it reads each number in the series. Figure 5-11 shows the general logic of a loop that calculates a running total.

### Figure 5-11 Logic for calculating a running total

![](img/cb50af9c16179642c9b2f83307a76847_285_0.png)

When the loop finishes, the accumulator will contain the total of the numbers that were read by the loop. Notice that the first step in the flowchart is to set the accumulator variable to 0. This is a critical step. Each time the loop reads a number, it adds it to the accumulator. If the accumulator starts with any value other than 0, it will not contain the correct total when the loop finishes.

Let's look at a program that calculates a running total. Program 5-12 calculates a company's total sales over a period of time by taking daily sales figures as input and calculating a running total of them as they are gathered.

## Program 5-12

```
1 // This program takes daily sales figures over a period of time
2 // and calculates their total.
3 #include <iostream>
4 #include <iomanip>
5 using namespace std;
6
7 int main()
8 {
9 int days; // Number of days
10 double total = 0.0; // Accumulator, initialized with 0
11
12 // Get the number of days.
13 cout << "For how many days do you have sales figures? ";
```
