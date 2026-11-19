
This allows us to code this line of the program in a little more general fashion using a variable to carry a value into the output operation instead of hard-coding the literal constant 10 into the output statement. You should try this usage in your own copy of this program.

### 3.6.2 The do ... while Statement

The do statement is somewhat the reverse of the while statement, but it is also closely related to it. The do of the do statement is simply a flag announcing the beginning of an iterative procedure. The do keyword is followed immediately by the scope of the procedure, which is followed by a while keyword and the round parentheses containing the conditional clause of the iteration, as shown in the general format below.

```
do { //scope of iteration }
while ( conditional clause);
```

By having this form, the do statement causes one execution of the scope of the iteration before a test is made of its conditional clause.

Just as with the while statement, we shall use an example to illustrate the context and setup of the do statement. A program using the do statement to perform the calculation of the factorial of the integer 10 will be used here. We shall see that the usage of the do statement requires the condition to revert to ( counter <= 10 ) because of the placement of the condition following the scope of the iteration. Otherwise, the procedure would not complete the tenth execution of the iteration.

```
#include <iostream>
using namespace std;
int main () {
int counter = 0, product = 1;
do
product *= ++counter;
while (counter <= 10);
cout << "The value of the factorial of " << counter << " is "
<< product << endl;
return 0;
}
```

The output displayed from running the program is

The value of the factorial of 10 is 3,628,800

Also, we see that the more generalized form of the output display can be used with this example, because the value remaining in the counter variable when the iteration terminates will be the same value which was used as the most recent multiplier of the product.

A note about usage: In most programming contexts the usage of do statements would expect to occur with about the same frequency as that of while statements. However, in practice there appears to be a strong tendency to favor while statements.

### 3.6.3 The for Statement

The for statement also does iteration control. However, it differs from the while and do statements because it allows much more initialization and iteration control in its header.

The general form of the for statement consists of a header containing three parts, with each part delimited internally by a semicolon (;). The general form of the for statement is as follows. (See Figure 3.6 below.)

```
for ( pre-iteration prologue;
conditional clause;
code to be executed at the end of each pass through the iteration )
{ // scope of code to be iterated }
```

### Iteration using for loop

Header of “for” loop

![](img/bfe72f12a9a4ab3e941c5daaf2dd2bcc_94_0.png)

Figure 3.6

The pre-iteration code includes those statements that are to be executed before the iteration actually begins. These statements may include the declaration and initializations of variables. If there is more than one statement in this section, all statements in this part except for the last are terminated by interspersed commas (,). The last is terminated by the semicolon (;). The conditional clause is the same type as the conditional clause in an if, while, or do statement and is evaluated in the same way. The scope may consist of one or more statements, and if there is more than one statement, the scope will be enclosed in curly brackets. Finally, the code that is to be executed at the end of each pass through the iteration consists of a series of one or more statements separated by interspersed commas as required.

As an example, the calculation of the value of the factorial of 10 can also be programmed using a for statement. See the program code below.

```
#include <iostream>
using namespace std;
int main () { int counter, product;
for (counter = product = 1; counter <= 10; ++counter)
product *= counter;
cout << "The value of the factorial of 10 is " << product << endl;
return 0;
}
```

The output displayed from running the program is

The value of the factorial of 10 is 3,628,800

In this example, the variables counter and product are both assigned a value of 1 prior to the beginning of the iteration. The product is multiplied by the counter while the value of the counter is less than or equal to 10. When counter exceeds a value of 10, the iteration is terminated. Also, at the end of each pass through the iteration, the value of counter is incremented.

You will notice that by pre-incrementing the counter variable in the iteration-terminator part of the for statement's header, the example above had to revert to the less general form of the output statement with the embedded literal constant 10. This regression can be avoided by removing the pre-increment of the counter variable from the iteration-terminator of the for statement header and inserting it back into the scope of the for, as follows.

```
#include <iostream>
using namespace std;
int main ( ) { int counter, product;
for ( counter = 0, product = 1; counter < 10; )
product *= ++counter;
cout << "The value of the factorial of " << counter << " is "
<< product << endl;
return 0;
}
```

The output displayed from running the program is

The value of the factorial of 10 is 3,628,800

As you can see, this change produced a need for several other changes. In the initialization part of the for loop header, the statement counter = product = 1 had to be split into two separate comma-separated statements because the variable counter now has to be initialized to 0. Also, the conditional part of the for statement header was changed to counter < 10 for the same reason.

In this example, the initiator code could have been moved out of the **for** statement header. Either it could have been moved to a position directly above the **for** statement or this code could have been made part of the declaration code for the variables by being used as initialization.

The example below shows the appearance of the code when the initialization code is moved directly above the **for** statement header.

```
#include <iostream>
using namespace std;
int main ( )
{
    int counter, product;
    counter = 0; product = 1;
    for ( ; counter < 10; )
    {
        product *= ++counter;
        cout << "The value of the factorial of " << counter << " is "
        << product << endl;
    }
    return 0;
}
```

The output displayed from running the program is

The value of the factorial of 10 is 3,628,800

The initial values for the **for** statement header could have been posted in the declaration statement for the two variables, as follows.

```
#include <iostream>
using namespace std;
int main ( ) { int counter = 0, product = 1;
for ( ; counter < 10; )
{
    product *= ++counter;
    cout << "The value of the factorial of " << counter << " is "
    << product << endl;
}
return 0;
}
```

The output displayed from running the program is

The value of the factorial of 10 is 3,628,800

In both of these last two examples, we see that only the conditional clause remains in the for statement header. In this case, the for header is functionally (and semantically) the same as the equivalent while statement header.

### 3.6.4 The continue and break Statements

It is sometimes desirable to depart from the scope of an iterative procedure. This can be done in two ways. First, if the departure is from only one iteration of the procedure and the following part of the iteration is anticipated to proceed to completion, the continue statement is used. Second, if the departure is from all remaining iterations, the break statement is used. The primary use of the break statement is within the cases of the switch statement, as discussed earlier in this chapter. Examples of the usages of these two statements are given below.

The continue statement can be used within an iterative procedure to avoid for one iteration the execution the contents of the procedure or part of its contents. For example, in the program above, if we wish to obtain only the product of all of the odd numbers, we can use an internal test for the even numbers that takes a continue statement as its target, as follows:

```
#include <iostream>
using namespace std;
int main ( ) { int counter = 0, product = 1;
for ( ; counter < 10; )
{ ++ counter;
