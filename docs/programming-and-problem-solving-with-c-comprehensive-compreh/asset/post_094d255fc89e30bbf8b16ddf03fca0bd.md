
The While solution requires a priming read so that **inputChar** has a value before the loop is entered. This isn't required for the Do-While solution because the input statement within the loop executes before the loop condition is evaluated.

Let's look at another example. Suppose a program needs to read a person's age interactively. The program requires that the age be positive. The following loops ensure that the input value is positive before the program proceeds any further.

### While Solution

```cpp
cout << "Enter your age: ";
cin >> age;
while (age <= 0)
{
    cout << "Your age must be positive." << endl;
    cout << "Enter your age: ";
    cin >> age;
}
```

### Do-While Solution

```cpp
do
{
    cout << "Enter your age: ";
    cin >> age;
    if (age <= 0)
        cout << "Your age must be positive." << endl;
} while (age <= 0);
```

Notice that the Do-While solution does not require the prompt and input steps to appear twice—once before the loop and once within it—but it does test the input value twice.

We can also use the Do-While to implement a count-controlled loop if we know in advance that the loop body should always execute at least once. Following are two versions of a loop to sum the integers from 1 through **n**.

```cpp
While Solution
sum = 0;
counter = 1;
while (counter <= n)
{
    sum = sum + counter;
    counter++;
}
```

```cpp
Do-While Solution
sum = 0;
counter = 1;
do
{
    sum = sum + counter;
    counter++;
} while (counter <= n);
```

If n is a positive number, both of these versions are equivalent. But if n is 0 or negative, the two loops give different results. In the While version, the final value of sum is 0 because the loop body is never entered. In the Do-While version, the final value of sum is 1 because the body executes once, after which the loop test is made.

Because the While statement tests the condition before executing the body of the loop, it is called a pretest loop. The Do-While statement does the opposite and thus is known as a posttest loop. FIGURE 7.1 compares the flow of control in the While and Do-While loops. After we look at some additional looping constructs, we offer some guidelines for determining when to use each type of loop.

![](img/bd41361c8cd4e736eeb035c1237fbe0f_433_0.png)

FIGURE 7.1 While and Do-While Loops

Here is a program that encloses the activity message code in a Do-While statement:

```cpp
// Activity program
// This program outputs an appropriate activity
// for a given temperature
//****************************************************************************
#include <iostream>
#include <string>
using namespace std;

int main()
{
    int temperature;    // The outside temperature
    int raining;
    char signal;        // Repeat while signal is 'c'
    do
    {
        // Read and echo temperature
        cout << "Enter the outside temperature: " << endl;
        cin >> temperature;
        cout << "Enter 1 if it is raining and 0 if it is not." << endl;
        cin >> raining;
        cout << "The current temperature is " << temperature;

        switch (raining)
        {
            case 0 : cout << " and it is not raining." << endl;
                if (temperature > 60)
                    cout << "Go for a walk." << endl;
                else
                    cout << "Read a good book." << endl;
                break;

            case 1 : cout << " and it is raining." << endl;
                if (temperature > 60)
                    cout << "Go to a movie." << endl;
                else
                    cout << "Read a good book." << endl;
                break;
        }
        cout << "Enter a 'c' to continue or a 'q' to quit." << endl;
        cin >> signal;
    } while (signal == 'c');

    return 0;
}
```

Here is a sample run of this program:

```
Enter the outside temperature:
65
Enter 1 if it is raining and 0 if it is not.
1
The current temperature is 65 and it is raining.
Go to a movie.
Enter a 'c' to continue or a 'q' to quit.
c
Enter the outside temperature:
65
Enter 1 if it is raining and 0 if it is not.
0
The current temperature is 65 and it is not raining.
Go for a walk.
Enter a 'c' to continue or a 'q' to quit.
c
Enter the outside temperature:
55
Enter 1 if it is raining and 0 if it is not.
1
The current temperature is 55 and it is raining.
Read a good book.
Enter a 'c' to continue or a 'q' to quit.
c
Enter the outside temperature:
55
Enter 1 if it is raining and 0 if it is not.
0
The current temperature is 55 and it is not raining.
Read a good book.
Enter a 'c' to continue or a 'q' to quit.
q
```

You might wonder why we would want to repeat this particular process. After all, the weather doesn't change that often, in spite of how it may seem on some days! The preceding loop is an example of what is called a test harness (or driver)—a very simple program that surrounds a module so that we can directly enter a series of test data values. In many situations, a module's implementation can be destined for placement deep inside a complex program, where it would be difficult to thoroughly test. By separately enclosing it in a test driver, we gain complete control of its environment and can directly supply the module's inputs and check its outputs to ensure that it is correct. Once it has been tested, the code can be transplanted to its final place in the real program, where we can have confidence that it will work correctly.

## QUICK CHECK

- 7.2.1 Which looping statement always executes its body at least once? (pp. 310–312)

- 7.2.2 Translate the following While loop into a Do-While loop: (p. 311)

```cpp
int x = 1;
int y = 0;
while (x <= 10)
{
    y = x + y;
}
```

- 7.2.3 What is another name for a Do-While loop? (p. 311)

## 7.3 The For Statement

The For statement is designed to simplify the writing of count-controlled loops.

The following statement prints out the integers from 1 through n:

```cpp
for (count = 1; count <= n; count++)
cout << count << endl;
```

This For statement means “Initialize the loop control variable count to 1. While count is less than or equal to n, execute the output statement and increment count by 1. Stop the loop after count has been incremented to n + 1.”

In C++, a For statement is merely a compact notation for a While loop. In fact, the compiler essentially translates a For statement into an equivalent While loop as follows:

![](img/bd41361c8cd4e736eeb035c1237fbe0f_436_0.png)

The syntax template for a For statement is shown here:

### For Statement

```cpp
for (InitStatement; Expression1; Expression2)
Statement
```

Expression1 is the While condition. InitStatement can be one of the following: the null statement (just a semicolon), a declaration statement (which always ends in a semicolon), or an expression statement (an expression ending in a semicolon). Therefore, a semicolon always appears before Expression1. (This semicolon isn't shown in the syntax template because InitStatement always ends with its own semicolon.) Most often, a For statement is written such that InitStatement initializes a loop control variable and Expression1 increments or decrements the loop control variable. Here are two loops that execute the same number of times (50):

```cpp
for (loopCount = 1; loopCount <= 50; loopCount++)
```

```cpp
for (loopCount = 50; loopCount >= 1; loopCount--)
```

Just like While loops, Do-While and For loops may be nested. For example, this nested For structure

```cpp
for (lastNum = 1; lastNum <= 7; lastNum++)
{
   for (numToPrint = 1; numToPrint <= lastNum; numToPrint++)
      cout << numToPrint;
   cout << endl;
}
```

prints the following triangle of numbers:

![](img/bd41361c8cd4e736eeb035c1237fbe0f_437_0.png)

Although For statements are used primarily to implement count-controlled loops, C++ allows you to write any While loop by using a For statement. To use For loops intelligently, you should know the following facts.

- 1. In the syntax template, InitStatement can be the null statement, and Expression2 is optional. If Expression2 is omitted, there is no statement for
