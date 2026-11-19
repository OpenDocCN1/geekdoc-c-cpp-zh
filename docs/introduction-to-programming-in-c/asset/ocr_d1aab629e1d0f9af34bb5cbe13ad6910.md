The output displayed from running the program is

The value of the factorial of 10 is 3,628,800

In both of these last two examples, we see that only the conditional clause remains in the for statement header. In this case, the for header is functionally (and semantically) the same as the equivalent while statement header.

# 3.6.4 The continue and break Statements

It is sometimes desirable to depart from the scope of an iterative procedure. This can be done in two ways. First, if the departure is from only one iteration of the procedure and the following part of the iteration is anticipated to proceed to completion, the continue statement is used. Second, if the departure is from all remaining iterations, the break statement is used. The primary use of the break statement is within the cases of the switch statement, as discussed earlier in this chapter. Examples of the usages of these two statements are given below.

The continue statement can be used within an iterative procedure to avoid for one iteration the execution the contents of the procedure or part of its contents. For example, in the program above, if we wish to obtain only the product of all of the odd numbers, we can use an internal test for the even numbers that takes a continue statement as its target, as follows:

```
#include <iostream>
using namespace std;
int main ( ) { int counter = 0, product = 1;
for ( ; counter < 10; )
{ ++ counter;
```