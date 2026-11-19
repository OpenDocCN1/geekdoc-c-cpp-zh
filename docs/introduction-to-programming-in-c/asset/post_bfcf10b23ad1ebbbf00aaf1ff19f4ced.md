
if (!(counter%2))
    continue;
    product *= counter;
}
cout << "The product of the positive odd integers less than "
     << counter << " is " << product << endl;
return 0;
}

The output displayed from running the program is

The product of the positive odd integers less than 10 is 945

This program takes the continue path for all of the values of counter that are even integers by taking the modulus to the base 2 of the current value of the variable counter.

If that value is 0, i.e., false, execution of the remainder of the scope is bypassed.

The following program illustrates the use of the break statement within the scope of a while statement. The program prompts the user to enter up to ten integer numbers. The conditional clause of the while loop is programmed to allow up to ten integers to be calculated. However, if the sum of the integers currently calculated is greater than 100, the break statement that is associated with the final if statement causes the termination of the loop. The execution proceeds immediately to the next statement following the scope terminator of the loop, which in this program is its final cout statement, where the sum and the count are displayed for the current program execution.

```
#include <iostream>
using namespace std;

int main ()
{ int counter = 0, product = 1, nr = 10;
cout << "The program will terminate normally after " << endl
<< "the sum of the integers is greater than 100" << endl
<< "or the counter of the while clause is greater than 10."
<< endl;
while (counter < nr) {
++counter;
product *= counter;
if ( product > 100) break;
}
cout << "Product is " << product << " with count " << counter
<< endl;
return 0;
}
```

The final line of output from this program will be

**Product is 120 with count 5**

The continue and break statements are very useful in resolving problems of program flow within while and for loops. However, they are controlling the continued execution of the loop from within the scope of the loop itself, instead of from the conditional clause of the loop header. Accordingly, they should be used carefully within loops, if at all.

Very often, redesign of an iterative loop and its header will allow us to program the loop more cleanly without the use of the continue and break statements.

There is an additional feature of the break statement that it may take the name of a target label as an operand. The usage of this feature is strongly discouraged because it functions exactly like a goto statement, creating unstructured, loop-oriented programs which can become very difficult to maintain.

### 3.6.5 Forever Loops

Now that we have removed the initiator code and the iteration-terminator code from the for statement header, we should also be aware that we can remove the conditional clause as well, to produce a for statement header with no content, as follows.

```
for (;;)
```

If a for statement contains this kind of a header, the governing condition is understood to always have a value of true. So the for statement will continue to execute forever unless there is some condition within the scope of such a for statement that causes the internal logic to break out of the scope of the for statement. The following program illustrates the previous program written as a forever loop, which contains an if and a break statement within the scope of the for statement.

```
#include <iostream>
using std::cout;
using std::endl;

int main() {
   int counter = 0, product = 1;
   for (;;) {
      if (counter >= 10)
         break;
      product *= ++counter;
   }
   cout << "The value of the factorial of " << counter << " is "
      << product << endl;
   return 0;
}
```

When the break statement is encountered, the iterative procedure is terminated and the execution proceeds to the statement following the scope of the procedure.

Likewise, the while statement and the do statement have a forever form. The while clause of the while and the do contains the following conditional clause, which is always true.

```
while (1)
```

Forever loops violate the concept of iteration control within the headers of the while and for statements, and should be avoided. If you feel you must use a forever loop, there is most likely an alternative formulation for the conditional clause that would not require the forever loop.

In the next chapter, we will consider a revision of the program above, which uses a while statement to control the flow of input into a program. That revision will demonstrate a more generalized method of managing the flow of data using the conditional clause of the while statement.

### Student Exercises

- 1. Write a program that uses the sizeof operator to determine and display the sizes in bytes on your system of the following variable types: char, int, and double.
- 2. Write a program that calculates and displays the sum of the first fifty positive integers.
- 3. Write another program that calculates and displays the running sum of the first fifty positive integers. (The running sum is the sum which is accumulated by adding together the current number and all of its predecessors. So there will be fifty running sums displayed from this program.)
- 4. Write another program that computes and displays the first fifty positive odd integers. Also, the program displays the sum of those integers.
- 5. Write a program that calculates and displays the product of the first ten positive odd integers.
- 6. Write a program that calculates and displays the factorials of the first ten positive integers. The factorial of a positive integer is the product of all of the integers from 1 up to and including the integer itself.
- 7. Write a program that calculates and displays the first ten Fibonacci numbers. The first two Fibonacci numbers are the integers 0 and 1, and the general formula for any succeeding Fibonacci number is that it is equal to the sum of its two immediate predecessors. So the third Fibonacci number is 1, the fourth is 2, and so forth.

## Chapter 4

## Introductory Keyboard Input

The fundamental paradigm of computer programming—Input, Process, Output—indicates that we should also cover material for doing inputs to a program. Now that we have covered output to the user's display monitor using the cout object and elementary programming for control of flow, we should also include some introductory material on keyboard inputs. This material is covered by the cin object.

### 4.1 The cin Object

For the cin object, the operator >> is defined as its input operator, and basic forms of the operator are defined for the elementary types of input fields, i.e., int, float, double, and char. The cin object has more complexity for elementary C++ programming than the cout object because it is receiving data into the program, and this input data must be tested to determine if it is appropriate to the field into which it is being entered. Two tests are commonly performed to ascertain minimum data integrity.

The first test is to test the cin object for end-of-file using a call to cin.eof(). In terms of keyboard input, end-of-file means that the user intends to enter no more data into the program via the keyboard. End-of-file for keyboard input can be accomplished on many systems by entering the Control-Z command. (Press down and hold the Ctrl key on the keyboard, then at the same time press down the Z key, and finally release both keys.) The end-of-file command is a privileged command and testing must be done for it before any other testing is done on the input data. If the user enters the Control-Z command, the user should be released from the program run and returned to the command mode of the system without any further visible program activity.

The second test of the cin object is for good data according to the field type, using the call to cin.good(). This system test is less inclusive because it is oriented primarily toward the validity of numeric data, i.e., int, float, and double. If a non-numeric input value is entered into a field of one of these three types, the program should send the run-time user an error message that invalid data has been entered. Depending upon the circumstances, the program may terminate immediately thereafter or may attempt to allow the user to re-input appropriate data. On the other hand, this test is not necessary for data of type char because all keyboard input data values are acceptable for a char field.

The following example provides sample testing for input to a numeric int data field. Note that the cin object is referred to implicitly in a using statement in this program's global area to illustrate its presence, although it is included in namespace std.

```
#include <iostream>
using namespace std;

int main ()
{ int a;
  cout << "Please enter an integer value: ";
```
