
```cpp
catch (bad_alloc)
{
    cout << "Ran out of memory!";
}
```

Of course, you can do other things besides simply giving a warning message, but the details of what you do will depend on your particular programming task.

## Rethrowing an Exception

It is legal to throw an exception within a catch block. In rare cases, you may want to catch an exception and then, depending on the details, decide to throw the same or a different exception for handling farther up the chain of exception-handling blocks.

## SELF-TEST EXERCISES

- 10. What happens when an exception is never caught?

- 11. Can you nest a try block inside another try block?

## CHAPTER SUMMARY

- Exception handling allows you to design and code the normal case for your program separately from the code that handles exceptional situations.

- An exception can be thrown in a try block. Alternatively, an exception can be thrown in a function definition that does not include a try block (or does not include a catch block to catch that type of exception). In this case, an invocation of the function can be placed in a try block.

- An exception is caught in a catch block.

- A try block may be followed by more than one catch block. In this case, always list the catch block for a more specific exception class before the catch block for a more general exception class.

- Do not overuse exceptions.

## Answers to Self-Test Exercises

- 1. Try block entered. Exception thrown with wait_time equal to 46 After catch block.

- 2. Try block entered.
  Leaving try block.
  After catch block.

- 3. throw_wait_time;

Note that the following is an `if` statement, not a `throw` statement, even though it contains a `throw` statement:

`if (wait_time > 30)`
`    throw wait_time;

4. When a `throw` statement is executed, that is the end of the enclosing `try` block. No other statements in the `try` block are executed, and control passes to the following `catch` block(s). When we say control passes to the following `catch` block, we mean that the value thrown is plugged in for the `catch` parameter (if any), and the code in the `catch` block is executed.

```
5. try
{
    cout << "Try block entered.";
    if (wait_time > 30)
        throw (wait_time);
    cout << "Leaving try block.";
}
```

```
6. catch(int thrown_value)
{
    cout << "Exception thrown with\n"
        << "wait_time equal to " << thrown_value << endl;
}
```

7. thrown_value is the catch-block parameter.

- 8. Trying.
  Starting sample_function.
  Catching.
  End of program.

- 9. Trying.
  Starting sample_function.
  Trying after call.
  End of program.

- 10. If an exception is not caught anywhere, then your program ends.

- 11. Yes, you can have a `try` block and corresponding `catch` blocks inside another larger `try` block. However, it would probably be better to place the inner `try` and `catch` blocks in a function definition and place an invocation of the function in the larger `try` block.

## PROGRAMMING PROJECTS

Visit www.myprogramminglab.com to complete many of these Programming Projects online and get instant feedback.

- 1. Write a program that converts 24-hour time to 12-hour time. The following is a sample dialogue:

```
Enter time in 24-hour notation:
13:07
That is the same as
1:07 PM
Again?(y/n)
y
Enter time in 24-hour notation:
10:15
That is the same as
10:15 AM
Again?(y/n)
y
Enter time in 24-hour notation:
10:65
There is no such time as 10:65
Try again:
Enter time in 24-hour notation:
16:05
That is the same as
4:05 PM
Again?(y/n)
n
End of program
```

You will define an exception class called TimeFormatMistake. If the user enters an illegal time, like 10:65 or even gibberish like 88*68, then your program will throw and catch a TimeFormatMistake.

- 2. Write a program that converts dates from numerical month/day format to alphabetic month/day (for example, 1/31 or 01/31 corresponds to January 31). The dialogue should be similar to that in Programming Project 1. You will define two exception classes, one called MonthError and another called DayError. If the user enters anything other than a legal month number (integers from 1 to 12), then your program will throw and catch a MonthError. Similarly, if the user enters anything other than a valid day number (integers from 1 to either 29, 30, or 31, depending on the month), then your program will throw and catch a DayError. To keep things simple, always allow 29 days for February.

- 3. Write a program that inputs numeric values from 1 through 10 and outputs a textual histogram of the values using *'s to count the number of occurrences of each value. The program should first ask the user how many numbers to enter. If the user enters a value that does not consist of all digits or a number outside the range 1 to 10, then an exception should be caught. (Hint: Input each number as a string, and then scan through the string to see if it contains all digits. If not, throw an exception. To convert a string str to an integer, use the following code:
atoi(str.c_str()));

The atoi function is described in Chapter 8.) Here is a sample dialogue:

```
How many numbers to enter?
5
Enter number 1:
one
Please enter your number using digits only. Try again.
Enter number 1:
9
Enter number 2:
3
Enter number 3:
3
Enter number 4:
33
The number must be between 1-10. Try again.
Enter number 4:
3
Enter number 5:
7
Here is the histogram of values:
1 :
2 :
3 : ***
4 :
5 :
6 :
7 : *
8 :
9 : *
10 :
```

- 4. Define a class named CheckedArray. The objects of this class are like regular arrays but have range checking. If a is an object of the class CheckedArray and i is an illegal index, then use of a[i] will cause your program to throw an exception (an object) of the class ArrayOutOfRangeError. Defining the class ArrayOutOfRangeError is part of this project. Note that, among other things, your CheckedArray class must have a suitable overloading of the[] operators, as discussed in Appendix 6.

- 5. Stacks were introduced in Chapters 13 and 14. Define a stack class for storing a stack of elements of type char. A stack object should be of fixed size; the size is a parameter to the constructor that creates the stack object. When used in a program, an object of the stack class will throw exceptions in the following situations:
    - Throw a StackOverflowException if the application program tries to push data onto a stack that is already full
    - Throw a StackEmptyException if the application program tries to pop data off an empty stack

   Defining the classes StackOverflowException and StackEmptyException is part of this project. Write a suitable test program.

- 6. (Based on a problem in Stroustrup, The C++ Programming Language, 3rd edition) Write a program consisting of functions calling one another to a calling depth of 10. Give each function an argument that specifies the level at which it is to throw an exception. The main function prompts for and receives input that specifies the calling depth (level) at which an exception will be thrown. The main function then calls the first function. The main function catches the exception and displays the level at which the exception was thrown. Don't forget the case where the depth is 0, where main must both throw and catch the exception.

   (Hints: You could use 10 different functions or 10 copies of the same function that call one another, but don't. Rather, for compact code, use a main function that calls another function that calls itself recursively. Suppose you do this: is the restriction on the calling depth necessary? This can be done without giving the function any additional arguments, but if you cannot do it that way, try adding an additional argument to the function.)

- 7. Programming Project 7 in Chapter 9 described a technique to emulate a two-dimensional array with wrapper functions around a one-dimensional array. If the indices of a desired entry in the two-dimensional array were invalid (for example, out of range), you were asked to print an error message and exit the program. Modify this program (or do it for the first time) to instead throw an ArrayOutOfRangeError exception if either the row or column indices are invalid. Your program should define the ArrayOutOfRangeError exception class.

- 8. A function that returns a special error code is often better implemented by throwing an exception instead. This way, the error code cannot be ignored or mistaken for valid data. The following class maintains an account balance.
