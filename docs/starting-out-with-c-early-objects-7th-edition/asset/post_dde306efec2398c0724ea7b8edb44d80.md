
| Starting Time of Call | Rate per Minute |
|---|---|
| 00:00-06:59 | $0.12 |
| 07:00-19:00 | 0.55 |
| 19:01-21:59 | 0.35 |

Write a program that asks for the starting time and the number of minutes of the call, and displays the charges. The program should ask for the time to be entered as a floating-point number in the form HH.MM. For example, 07:00 hours will be entered as 07.00, and 16:28 hours will be entered as 16.28.

Input Validation: The program should not accept times that are greater than 23:59. Also, no number whose last two digits are greater than 59 should be accepted. Hint: Assuming that a floating-point variable, the following expression will give you its fractional part: `num - static_cast<int>(num)`

## 20. Freezing and Boiling Points

The following table lists the freezing and boiling points of several substances. Write a program that asks the user to enter a temperature, and then shows all the substances that will freeze at that temperature and all that will boil at that temperature. For example, if the user enters -20 the program should report that water will freeze and oxygen will boil at that temperature.

| Substance | Freezing Point (°F) | Boiling Point (°F) |
|---|---|---|
| Ethyl alcohol | -173 | 172 |
| Mercury | -38 | 676 |
| Oxygen | -362 | -306 |
| Water | 32 | 212 |

## 21. Using Files—Freezing and Boiling Points Modification

Modify the freezing and boiling points program described in Programming Challenge 20 so it reads its input from a file instead of from the keyboard. Perform the necessary tests to ensure that if an error occurs when a file is opened, if an error occurs, display a message informing the user. The following data to test your program can be found in the FreezeBoil.dat file.

| | | | |
|---|---|---|---|
| -172 | -38 | -392 | 32 |
| 212 | 976 | 966 | 212 |

It is important that your program read the data from the file in the same order it is written in the file. Notice that the four freezing point values are first, followed by the four boiling point values.

## 22. Using Files—Internet Service Provider Part 1

An Internet service provider has three different subscription packages for its customers:

- Package A: For $9.95 per month 10 hours of access are provided. Additional hours are $2.00 per hour.
- Package B: For $14.95 per month 20 hours of access are provided. Additional hours are $1.00 per hour.
- Package C: For $19.95 per month unlimited access is provided.

Write a program that calculates a customer's monthly bill. It should input customer name, which package the customer has purchased, and how many hours were used. It should then create a bill that includes the input information and the total amount due. The bill should be written to a file.

Input Validation: Be sure the user only selects package A, B, or C. Also, the number of hours used in a month cannot exceed 744.

## 23. Using Files—Internet Service Provider Part 2

Modify the program in problem 22 so it also displays how much money Package A customers would save if they purchased packages B or C, and how much money package B customers would save if they purchased package C. If there would be no savings, no message should be printed.

## 24. Using Files—Internet Service Provider Part 3

Months with 30 days have 720 hours, and months with 31 days have 744 hours. February, with 28 days, has 672 hours. Enhance the input validation of the Internet Service Provider program by validating the month entered by the user (by name), and validating that the number of hours entered is not more than the maximum for the entire month. Here is a table of the months, their days, and number of hours in each.

| Month | Days | Hours |
|---|---|---|
| January, March, May, July, August, October, December | 31 | 744 |
| April, June, September, November | 30 | 720 |
| February | 28 | 672 |

## CHAPTER 5 Looping

### TOPICS

- 5.1 The Increment and Decrement Operators
- 5.2 Introduction to Loops: The while Loop
- 5.3 Using the while Loop for Input Validation
- 5.4 Counters
- 5.5 The do-while Loop
- 5.6 The for Loop
- 5.7 Keeping a Running Total
- 5.8 Sentinels
- 5.9 Using a Loop to Read Data from a File
- 5.10 Focus on Software Engineering: Deciding Which Loop to Use
- 5.11 Nested Loops
- 5.12 Breaking Out of a Loop
- 5.13 The continue Statement
- 5.14 Focus on Testing and Debugging: Creating Good Test Data
- 5.15 Central Mountain Credit Union Case Study
- 5.16 Tying It All Together: What a Colorful World

### 5.1 The Increment and Decrement Operators

CONCEPT: C++ provides a pair of unary operators for incrementing and decrementing variables.

To increment a value means to increase it, and to decrement a value means to decrease it. In the example below, gypsyWages is incremented by 10 and numSoda is decremented by 3.

```
gypsyWages = gypsyWages + 10;
numSoda = numSoda - 3;
```

Although the values stored in variables can be increased or decreased by any amount, it is particularly common to increment them or decrement them by 1. In fact, if we say that a variable is being incremented or decremented without saying by how much, it is understood that it is being incremented or decremented by 1.

C++ provides a pair of unary operators to do this. The ++ operator increases its operand's value by 1. The -- operator decreases its operand's value by 1.

Here are three different ways to increment the value of the variable num by 1.

```
num = num + 1;
num += 1;
num++;
```

And here are three different ways to decrement it by 1:

```
num = num - 1;
num -= 1;
num--;
```

> NOTE: The expression ++num is pronounced "num plus plus," and num-- is pronounced "num minus minus."

Our examples so far show the increment and decrement operators used in postfix mode, which means the operator is placed after the variable. The operators are also used in prefix mode, where the operator is placed before the variable name:

```
++num;
num--;
```

In both prefix and postfix mode, these operators add 1 to, or subtract 1 from, their operand. The following example illustrates the use of these operators in both prefix and postfix mode. Notice that there is no space between the name of the variable and the ++ or -- operator preceding it or following it.

```
num = 4;    // num now has the value 4
++num;      // num now has the value 5
num--;      // num now has the value 4 again
--num;      // num now has the value 3 again
num++;      // num now has the value 4 again
```

Program 5-1 includes these five lines of code along with cout statements to further illustrate how they work.

### Program 5-1

```cpp
// While this program demonstrates the ++ and -- operators,
// it also demonstrates incrementing
// using namespace std;
int main()
{
    int num = 4; // num starts out with 4
    cout << "The value in num is " << num << endl;
    // Using the prefix ++ to increment num
    ++num;
    cout << "Now the variable num is " << num << endl;
    // Using the prefix ++ to increment num again
    ++num;
    cout << "Now the variable num is " << num << endl;
    // Using the prefix -- to decrement num
    --num;
    cout << "Now the variable num is " << num << endl;
    // Using the postfix ++ to increment num
    num++;
    cout << "Now the variable num is " << num << endl;
    // Using the postfix -- to decrement num
    num--;
    cout << "Now the variable num is " << num << endl;
    return 0;
}
```

### Program Output

The variable num is 4.
I will now increment num.
Now the variable num is 5.
I will now increment num again.
Now the variable num is 6.
I will now decrement num.
Now the variable num is 5.
I will now increment num again.
Now the variable num is 6.
I will now decrement num again.
Now the variable num is 5

### The Difference Between Postfix and Prefix Modes

In the simple statements used in Program 5-1, it doesn't matter if the increment or decrement operator is used in postfix or prefix mode. The difference is important, however, when these operators are used in statements that do more than just increment or decrement. For example, look at the following lines:

```
count += 1
```

This count statement is doing two things: 1) displaying the value of sum, and 2) incrementing sum. But which happens first? count will display a different value if sum is incremented first than if it is displayed before it is incremented. Whether the value of the increment operator depends on

Postfix mode causes the increment to happen after the value of the variable is used in the expression. In the example, count will display 4, then sum will be incremented to 5. Prefix mode, however, causes the increment to happen first. In the following statements, sum will first be incremented to 5, then count will display 5:

```
count += 1
```

Program 5-1 illustrates these dynamics further by placing increment and decrement operators in count statements. This makes it easy to see the difference between using them in prefix and postfix mode. Operators should not normally be used in this way in properly written applications. It is not recommended to place increment or decrement operators in count statements. So you should not write code like this.
