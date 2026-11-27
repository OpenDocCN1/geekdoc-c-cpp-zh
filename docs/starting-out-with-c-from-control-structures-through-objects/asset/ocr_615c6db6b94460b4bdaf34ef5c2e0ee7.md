In a while loop, this means the program jumps to the test expression at the top of the loop. As usual, if the expression is still true, the next iteration begins. In a do-while loop, the program jumps to the test expression at the bottom of the loop, which determines whether the next iteration will begin. In a for loop, continue causes the update expression to be executed, and then the test expression to be evaluated.

The following program segment demonstrates the use of continue in a while loop:

```
```cpp
int testVal = 0;
while (testVal++ < 10)
{
    if (testVal == 4)
        continue;
    cout << testVal << " ";
}
```
```

This loop looks like it displays the integers 1 through 10. When testVal is equal to 4, however, the continue statement causes the loop to skip the cout statement and begin the next iteration. The output of the loop is

1 2 3 5 6 7 8 9 10

Program 5-26 demonstrates the continue statement. The program calculates the charges for DVD rentals, where every current release cost $3.50 and all others cost $2.50. If a customer rents several DVDs, every third one is free. The continue statement is used to skip the part of the loop that calculates the charges for every third DVD.

# Program 5-26

```
```cpp
1 // This program calculates the charges for DVD rentals.
2 // Every third DVD is free.
3 #include <iostream>
4 #include <iomanip>
5 using namespace std;
6
7 int main()
8 {
9     int dvdCount = 1; // DVD counter
10    int numDVDs; // Number of DVDs rented
11    double total = 0.0; // Accumulator
12    char current; // Current release, Y or N
13
14    // Get the number of DVDs.
15    cout << "How many DVDs are being rented? ";
16    cin >> numDVDs;
17
18    // Determine the charges.
19    do
20    {
21        if ((dvdCount % 3) == 0)
22        {
23            cout << "DVD #" << dvdCount << " is free!\n";
24            continue; // Immediately start the next iteration
25        }
```
```