
In this case two separate if statements are needed because with a score below 60 we do not want either message to be displayed, and with a score of 80 or higher we want both messages to be displayed.

On the other hand, if the two conditions are mutually exclusive, such that one must be true and the other false, an if/else statement should be used. Here is an example:

```
if (score >= 60) // Do NOT use 2 if statements here
    cout << "You passed. \n";
if (score < 60)
    cout << "You failed. \n";
```

Here the two test conditions are mutually exclusive. Either it is true that the score is 60 or higher, in which case the first message should be displayed, or it is false and the score is below 60, in which case the second message should be displayed. Therefore these two statements should be combined into a single if/else construct, like this:

```
if (score >= 60) // Use a single if/else statement instead
    cout << "You passed. \n";
else
    cout << "You failed. \n";
```

Program 4-3 used a single if/else statement to test the integer variable number to see if it was even or odd because these are mutually exclusive conditions. If a number is evenly divisible by 2, it is even. If not, it must be odd. Program 4-4 includes another case where if/else is the right construct to use. It shows how to make sure a program does not attempt to perform division by zero.

Division by zero is mathematically impossible to perform and it normally causes a program to crash. This means the program will prematurely stop running, sometimes with an error message. Program 4-4 shows a way to test the value of a divisor before the division takes place.

## Program 4-4

```
// This program makes sure that the divisor is not
// equal to 0 before it performs a divide operation.
#include <iostream>
using namespace std;

int main()
{
   double num1, num2, quotient;

   // Get the two numbers
   cout << "Enter two numbers: ";
   cin >> num1 >> num2;

   // If num2 is not zero, perform the division.
   if (num2 != 0)
   {
      quotient = num1 / num2;
      cout << "The quotient of " << num1 << " divided by "
```

## Program 4-4 (continued)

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

## Program Output with Example Input Shown in Bold

Enter two numbers: 10 0[Enter]
Division by zero is not possible.
Please run the program again and enter a number other than zero.

Notice how line 15 of Program 4-4 tests the value of num2. If the user enters anything other than zero, the lines controlled by the if are executed, allowing the division to be performed and the result to be displayed. But if the user enters a zero for num2, the lines controlled by the else are executed instead, causing an error message to be displayed. Notice also the braces on lines 22 and 26. As with the if part of an if construct, if you wish to execute more than one statement in the else part, these statements must be placed inside a set of braces. Otherwise the else only controls a single statement.

## Comparing Floating-Point Numbers

Testing floating-point numbers for equality can sometimes give erroneous results. Because of a lack of precision or round-off errors, a number that should be mathematically equal to another might not be. In Program 4-5, the number 6 is multiplied by 0.666667, a decimal version of 2/3. Of course, 6 times 2/3 is 4. The program, however, disagrees.

## Program 4-5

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
10 // 2/3 of 6 should be 4. If you print result, 4 is displayed.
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

## Program 4-5 (continued)

### Program Output

```
result = 4
result DOES NOT equal 4!
```

Typically, the value in result will be a number just short of 4, like 3.999996. To prevent errors like this, it is wise to stick with greater-than and less-than comparisons when using floating-point numbers. For example, instead of testing if the result equals 4.0, you could test to see if it is very close to 4.0. Program 4-6 demonstrates this technique.

## Program 4-6

```
// This program demonstrates how to safely test a floating-point number
// to see if it is, for all practical purposes, equal to some value.
#include <iostream>
#include <cmath>
using namespace std;

int main()
{
   double result = .666667 * 6.0;

   // 2/3 of 6 should be 4 and, if you print result, 4 is displayed.
   cout << "result = " << result << endl;

   // However, internally result is NOT precisely equal to 4.
   // So test to see if it is "close" to 4.
   if (abs(result - 4.0) < .0001)
   cout << "result DOES equal 4!" << endl;
   else
   cout << "result DOES NOT equal 4!" << endl;
   return 0;
}
```

### Program Output

```
result = 4
result DOES equal 4!
```

Line 16 of the program uses the abs function introduced in Chapter 3. Recall that it returns the absolute value of the argument. By using it, we ensure that the test condition will be true if the difference between result and 4.0 is less than .0001, regardless of whether result is just a tiny bit smaller or a tiny bit larger than .0001.

## Checkpoint

- 4.12 Write an if/else statement that assigns 0.10 to commission unless sales is greater than or equal to 50,000.00, in which case it assigns 0.20 to commission.

- 4.13 Write an if/else statement that assigns 1 to x if y is equal to 100. Otherwise it should assign 0 to x.

- 4.14 Write an if/else statement that assigns .10 to the variable discount if the Boolean flag variable prepaid is true and assigns 0.0 to discount if prepaid is false.

- 4.15 True or false: The following if/else statements cause the same output to display.

```
A) if (x > y)
    cout << "x is greater than y.\n";
else
    cout << "x is not greater than y.\n";
```

```
B) if (x == y)
    cout << "x is not greater than y.\n";
else
    cout << "x is greater than y.\n";
```

- 4.16 Will the if/else statement shown on the right below function exactly the same as the two separate if statements shown on the left?

```
if (x < y)        if (x < y)
    cout << 1;        cout << 1;
if (x > y)        else
    cout << 2;        cout << 2;
```

## 4.4 The if/else if Statement

### CONCEPT

The if/else if statement is a chain of if statements. They perform their tests, one after the other, until one of them is found to be true.

We make certain mental decisions by using sets of different but related rules. For example, we might decide the type of coat or jacket to wear by consulting the following rules:

- if it is very cold, wear a heavy coat,
- else, if it is chilly, wear a light jacket,
- else, if it is windy, wear a windbreaker,
- else, if it is hot, wear no jacket.

The purpose of these rules is to determine which type of outer garment to wear. If it is cold, the first rule dictates that a heavy coat must be worn. All the other rules are then ignored. If the first rule doesn't apply, however (if it is not cold), then the second rule is consulted. If that rule doesn't apply, the third rule is consulted, and so forth.

The way these rules are connected is very important. If they were consulted individually, we might go out of the house wearing the wrong jacket or, possibly, more than one jacket. For instance, if it is windy, the third rule says to wear a windbreaker. What if it is both windy and very cold? Will we wear a windbreaker? A heavy coat? Both? Because of the order that the rules are consulted in, the first rule will determine that a heavy coat is needed. The third rule will not be consulted, and we will go outside wearing the most appropriate garment.

This type of decision making is also very common in programming. In C++ it can be accomplished through the if/else if statement. Figure 4-5 shows its format and a flowchart visually depicting how it works.
