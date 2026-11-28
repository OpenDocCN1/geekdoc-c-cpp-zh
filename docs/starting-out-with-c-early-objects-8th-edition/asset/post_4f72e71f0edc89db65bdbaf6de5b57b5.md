
allow them to be called with int arguments as well. So, for example, both of the following will work to print the square root of 30.

```cpp
cout << sqrt(30.0); // Displays 5.47723
cout << sqrt(30); // Displays 5.47723
```

Program 3-31 shows the sqrt function being used to find the hypotenuse of a right triangle. The program uses the following formula, taken from the Pythagorean theorem:

![](img/34e6087a6b084e502c9233c5b61bc3ee_158_0.png)

In the formula, c is the length of the hypotenuse, and a and b are the lengths of the other sides of the triangle.

## Program 3-31

```cpp
// This program inputs the lengths of the two sides of a right
// triangle, then calculates and displays the length of the hypotenuse.
#include <iostream>
#include <cmath> // Header file needed to use the sqrt function
using namespace std;

int main()
{
   double a, b, c;

   // Get the length of the two sides
   cout << "Enter the length of side a: ";
   cin >> a;
   cout << "Enter the length of side b: ";
   cin >> b;

   // Compute and display the length of the hypotenuse
   c = sqrt(pow(a, 2.0) + pow(b, 2.0));

   cout << "The length of the hypotenuse is ";
   cout << c << endl;
   return 0;
}
```

### Program Output with Example Input Shown in Bold

Enter the length of side a: 5.0[Enter]
Enter the length of side b: 12.0[Enter]
The length of the hypotenuse is 13

The following statement, taken from line 18 of Program 3-31, calculates the square root of the sum of the squares of the triangle's two sides:

```cpp
c = sqrt(pow(a, 2.0) + pow(b, 2.0));
```

Notice that the following mathematical expression is used as the sqrt function's argument:

```cpp
pow(a, 2.0) + pow(b, 2.0)
```

This expression calls the pow function twice: once to calculate the square of a and again to calculate the square of b. These two squares are then added together, and the sum is sent to the sqrt function.

## Random Numbers

Some programs need to use randomly generated numbers. The C++ library has a function called rand() for this purpose. To use the rand() function, you must include the cstdlib header file in your program. The number returned by the function is a non-negative integer. Here is an example of how it is used.

```cpp
randomNum = rand();
```

However, the numbers returned by the function are really pseudorandom. This means they have the appearance and properties of random numbers, but in reality are not random. They are actually generated with an algorithm. The algorithm needs a starting value, called a seed, to generate the numbers. If it is not given one, it will produce the same stream of numbers each time it is run. Program 3-32 illustrates this.

## Program 3-32

```cpp
// This program demonstrates what happens in C++ if you
// try to generate random numbers without setting a "seed".
#include <iostream>
#include <cstdlib> // Header file needed to use rand
using namespace std;

int main()
{
   // Generate and print three random numbers
   cout << rand() << "   " ;
   cout << rand() << "   " ;
   cout << rand() << endl;

   return 0;
}
```

| Program Output from Run 1 | Program Output from Run 2 |
|---|---|
| 41 18467 6334 | 41 18467 6334 |

To get a different stream of random numbers each time you run the program, you must provide a seed for the random number generator to start with. In C++ this is done by calling the srand function. Program 3-33 illustrates this. Notice that the srand function is called on line 16 before rand is ever called, and that rand is only called once for the whole program.

Notice also that the variable created in line 9 to hold the seed is declared to be unsigned. As you may recall, this data type holds only non-negative integers. This is the data type the srand function expects to receive when it is called, so making the variable unsigned guarantees that no negative numbers will be sent to srand.

## Program 3-33

```cpp
// This program demonstrates using random numbers when a
// "seed" is provided for the random number generator.
#include <iostream>
#include <cstdlib> // Header file needed to use srand and rand
using namespace std;

int main()
{
   unsigned seed; // Random generator seed

   // Get a "seed" value from the user
   cout << "Enter a seed value: ";
   cin >> seed;

   // Set the random generator seed before calling rand()
   srand(seed);

   // Now generate and print three random numbers
   cout << rand() << " " << " ";
   cout << rand() << " " << " ";
   cout << rand() << endl;

   return 0;
}
```

### Program Output with Example Input Shown in Bold

**Run 1:**
Enter a seed value: **19**[Enter]
100 15331 209

**Run 2:**
Enter a seed value: **171**[Enter]
597 10689 28587

As you can see from the Program 3-33 output, each time the program is run with a different seed, a different stream of random numbers is generated. However, if we run the program a third time using 19 or 171 as the seed again, we will get exactly the same numbers we did the first time.

> **NOTE:** The stream of random numbers generated on your computer system may be different.

Notice that on line 13 of Program 3-33 `cin` is used to get a value from the user for the random number generator seed. Another common practice for getting a seed value is to call the `time` function, which is part of the C++ standard library. This function returns the number of seconds that have elapsed since midnight, January 1, 1970, so it will provide a different seed value each time the program is run. Program 3-34 illustrates the use of the `time` function, which appears on line 13 of the program. Notice that when you call it, you must pass 0 as an argument. Notice also that Program 3-34 has a new header file, `ctime`, which is included on line 5. This header file is needed to use `time`.

## Program 3-34

```cpp
// This program demonstrates using the C++ time function
// to provide a "seed" for the random number generator.
#include <iostream>
#include <cstdlib>   // Header file needed to use srand and rand
#include <ctime>     // Header file needed to use time
using namespace std;

int main()
{
   unsigned seed;    // Random generator seed

   // Use the time function to get a "seed" value for srand
   seed = time(0);
   srand(seed);

   // Now generate and print three random numbers
   cout << rand() << "   " << "   ";
   cout << rand() << "   " << "   ";
   cout << rand() << endl;

   return 0;
}
```

### Program Output

| 2961 | 21716 | 181 |
|---|---|---|

The above output was produced by one sample run. It will be different every time you run the program.

## Limiting the Range of a Random Number

Sometimes a program needs a random number in a specific range. To limit the range of the random number to an integer between 1 and some maximum value max, you can use the following formula.

```cpp
number = rand() % max + 1;
```

For example, to generate a random number in the range of 1 through 6 to represent the roll of a dice, you would use

```cpp
dice = rand() % 6 + 1;
```

Here is how the statement works. Recall that the modulus operator gives us the remainder of an integer divide. When the positive integer returned by the rand function is divided by 6, the remainder will be a number between 0 and 5. Because we want a number between 1 and 6, we simply add 1 to it.

This idea can be extended to produce a random number in any range. For example, suppose a program needs a random number in the range of 10–18. Since that range includes 9 numbers, we could use the following line of code:

```cpp
number = rand() % 9 + 10;
```

The operation rand() % 9 gives us a number between 0 and 8. Adding 10 to it give us the desired result, a number in the range 10 to 18.

## Checkpoint

- 3.29 Assume the variables `angle1` and `angle2` hold angles stored in radians. Write a statement that adds the sine of `angle1` to the cosine of `angle2` and stores the result in the variable `x`.

- 3.30 To find the cube root (the third root) of a number, raise it to the power of 1/3. To find the fourth root of a number, raise it to the power of 1/4. Write a statement that will find the fifth root of the variable `x` and store the result in the variable `y`.

- 3.31 Write a statement that produces a random number between 1 and 100 and stores it in the variable `luckyNumber`.

## 3.11 Focus on Debugging: Hand Tracing a Program

Hand tracing is a debugging process where you pretend that you are the computer executing a program. You step through each of the program’s statements one by one. As you look at a statement, you record the contents that each variable will have after the statement executes. This process is helpful in finding mathematical mistakes and other logic errors.

To hand trace a program you construct a chart with a column for each variable. The rows in the chart correspond to the lines in the program. For example, Program 3-35 is shown with a hand trace chart. The program uses the following four variables: `num1`, `num2`, `num3`, and `avg`. Notice that the hand trace chart has a column for each variable and a row for each line of code in function `main`.

### Program 3-35 (with hand trace chart empty)

```cpp
// This program computes and displays the average of three numbers
// entered by the user. However, it contains a bug. Can you find it?
#include <iostream>
using namespace std;

int main()
{
   double num1, num2, num3, avg;

   cout << "Enter the first number: ";
   cin >> num1;
   cout << "Enter the second number: ";
   cin >> num2;
   cout << "Enter the third number: ";
   cin >> num3;
   avg = num1 + num2 + num3 / 3;
   cout << "The average is " << avg << endl;
   return 0;
}
```

| num1 | num2 | num3 | avg |
| :--- | :--- | :--- | :--- |
| | | | |
| | | | |
| | | | |
| | | | |
| | | | |
| | | | |
| | | | |
| | | | |
| | | | |
