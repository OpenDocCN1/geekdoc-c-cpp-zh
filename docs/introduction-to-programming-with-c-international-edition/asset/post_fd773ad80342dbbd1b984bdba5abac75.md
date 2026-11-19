
The program uses the control variable count to control the execution of the loop. count is initially 0 (line 9) and is increased by 1 in each iteration (line 45). A subtraction question is displayed and processed in each iteration. The program obtains the time before the test starts in line 10, and the time after the test ends in line 48, and computes the test time in line 49.

## 5.2.4 Controlling a Loop with User Confirmation

The preceding example executes the loop five times. If you want the user to decide whether to continue, you can offer a user confirmation. The template of the program can be coded as follows:

```cpp
char continueLoop = 'Y';
while (continueLoop == 'Y') {
    // Execute the loop body once
    ...
    // Prompt the user for confirmation
    cout << "Enter Y to continue and N to quit: ";
    cin >> continueLoop;
}
```

You can rewrite Listing 5.4 with user confirmation to let the user decide whether to advance to the next question.

## 5.2.5 Controlling a Loop with a Sentinel Value

Another common technique for controlling a loop is to designate a special value when reading and processing a set of values. This special input value, known as a sentinel value, signifies the end of the input. A loop that uses a sentinel value to control its execution is called a sentinel-controlled loop.

Listing 5.5 gives a program that reads and calculates the sum of an unspecified number of integers. The input 0 signifies the end of the input. Do you need to declare a new variable for each input value? No. Just use a variable named data (line 8) to store the input value and use a variable named sum (line 12) to store the total. When a value is read, assign it to data (lines 9, 10, and add it to sum (line 15) if it is not zero.

## Listing 5.5 SentinelValue.cpp

```cpp
#include <iostream>
using namespace std;
int main()
{
   cout << "Enter an integer (the input ends " <<
      "if it is 0): ";
   int data;
   cin >> data;
   // Keep reading data until the input is 0
   int sum = 0;
   while (data != 0)
   {
      sum += data;
      // Read the next data
      cout << "Enter an integer (the input ends " <<
         "if it is 0): ";
      cin >> data;
   }
   cout << "The sum is " << sum << endl;
   return 0;
}
```

- confirmation
- sentinel value
- sentinel-controlled loop
- input
- loop

```
Enter an integer (the input ends if it is 0): 2 <Enter>
Enter an integer (the input ends if it is 0): 3 <Enter>
Enter an integer (the input ends if it is 0): 4 <Enter>
Enter an integer (the input ends if it is 0): 0 <Enter>
The sum is 9
```

| Line# | data | sum | Output |
| :--- | :--- | :--- | :--- |
| 9 | 2 | | |
| 12 | | 0 | |
| iteration 1 | 15 | | 2 |
| | 20 | 3 | |
| iteration 2 | 15 | | 5 |
| | 20 | 4 | |
| iteration 3 | 15 | | 9 |
| | 20 | 0 | |
| 23 | | | The sum is 9 |

If data is not 0, it is added to the sum (line 15) and the next items of input data are read (lines 18–20). If data is 0, the loop terminates. The input value 0 is the sentinel value for this loop. Note that if the first input read is 0, the loop body never executes, and the resulting sum is 0.

> ### Caution
> Don't use floating-point values for equality checking in a loop control expression. Because floating-point values are approximations for some values, using them can result in imprecise counter values and inaccurate results.
> 
> Consider the following code for computing 1 + 0.9 + 0.8 + ... + 0.1:
>
> ```cpp
> double item = 1; double sum = 0;
> while (item != 0.0) // No guarantee item will be 0
> {
>     sum += item;
>     item -= 0.1;
> }
> cout << "sum = " << sum << endl;
> ```
>
> Variable item starts with 1 and is reduced by 0.1 each time the loop body is executed. The loop should terminate when item becomes 0. However, there is no guarantee that item will be exactly 0, because the floating-point arithmetic is approximated. This loop seems fine, but actually, it is an infinite loop.

## 5.2.6 Input and Output Redirections

In the preceding example, if you have a lot of data to enter, it would be cumbersome to type from the keyboard. You may store the data separated by whitespaces in a text file, say input.txt, and run the program using the following command:

```
SentinelValue.exe < input.txt
```

This command is called input redirection. The program takes the input from the file input.txt rather than having the user type the data from the keyboard at runtime. Suppose the contents of the file are

```
2 3 4 5 6 7 8 9 12 23 32
23 45 67 89 12 34 35 3 1 2 4 0
```

The program should set sum to 518. Note that SentinelValue.exe can be obtained using the command-line compiler command:

```
g++ SentinelValue.cpp -o SentinelValue.exe
```

Similarly, output redirection can send the output to a file rather than displaying it on the console. The command for output redirection is as follows:

```
SentinelValue.exe > output.txt
```

Input and output redirection can be used in the same command. For example, the following command gets input from input.txt and sends output to output.txt:

```
SentinelValue.exe < input.txt > output.txt
```

Run the program to see what contents are in output.txt.

## 5.2.7 Reading All Data from a File

Listing 4.11 reads three numbers from the data file. If you have many numbers to read, you will have to write a loop to read all of them. If you don't know how many numbers are in the file and want to read them all, how do you know the end of file? You can invoke the eof() function on the input object to detect it. Listing 5.6 revises Listing 4.10 SimpleFileInput.cpp to read all numbers from the file numbers.txt.

## LISTING 5.6 ReadAllData.cpp

```cpp
#include <iostream>
#include <fstream>
using namespace std;

int main()
{
    // Open a file
    ifstream input("score.txt");

    double sum = 0;
    double number;
    while (!input.eof()) // Continue if not end of file
    {
        input >> number; // Read data
        cout << number << " "; // Display data
        sum += number;
    }

    input.close();

    cout << "\nSum is " << sum << endl;

    return 0;
}
```

```
95 56 34
Total score is 185
Done
```

The program reads data in a loop (lines 12–17). Each iteration of the loop reads one number. The loop terminates when the input reaches the end of file. When there is nothing more to read, eof() returns true. For this program to work correctly, there shouldn’t be any blank characters after the last number in the file. In Chapter 13, we will discuss how to improve the program for handling the unusual cases for blank characters after the last number in the file.

## 5.1 Analyze the following code. Is count < 100 always true, always false, or sometimes true or sometimes false at Point A, Point B, and Point C?

```cpp
int count = 0;
while (count < 100)
{
    // Point A
    cout << "Welcome to C++!\n";
    count++;
    // Point B
}
// Point C
```

## 5.2 What is wrong if guess is initialized to 0 in line 14 in Listing 5.3?

## 5.3 How many times are the following loop bodies repeated? What is the printout of each loop?

```cpp
int i = 1;
while (i < 10)
if (i % 2 == 0)
cout << i << endl;
```

```cpp
int i = 1;
while (i < 10)
if (i % 2 == 0)
cout << i++ << endl;
```

```cpp
int i = 1;
while (i < 10)
if (i++ % 2 == 0)
cout << i << endl;
```

## 5.4 Suppose the input is 2 3 4 5 0. What is the output of the following code?

```cpp
#include <iostream>
using namespace std;

int main()
{
    int number;
    cin >> number;
    int max = number;

    while (number != 0)
    {
        cin >> number;
        if (number > max)
        max = number;
    }

    cout << "max is " << max << endl;
    cout << "number " << number << endl;

    return 0;
}
```

## 5.5 What is the output of the following code? Explain.

```cpp
int x = 80000000;
while (x > 0)
x++;
cout << "x is " << x << endl;
```

## 5.6 How do you test end of the file when reading data from a file?

## 5.3 The do-while Loop

A do-while loop is the same as a while loop except that it executes the loop body first and then checks a loop continuation condition.

The do-while loop is a variation of the while loop. Its syntax is as follows:

```cpp
do
{
    // Loop body;
    Statement(s);
} while (loop-continuation-condition);
```

Its execution flowchart is shown in Figure 5.2.

The loop body is executed first. Then the loop-continuation-condition is evaluated. If the evaluation is true, the loop body is executed again; otherwise the do-while loop terminates. The major difference between a while and a do-while loop is the order in which the loop-continuation-condition is evaluated and the loop body executed. The while and do-while loops have equal expressive power. Sometimes one is more convenient than the other. For example, you can rewrite the while loop in Listing 5.5 using a do-while loop, as shown in Listing 5.7.
