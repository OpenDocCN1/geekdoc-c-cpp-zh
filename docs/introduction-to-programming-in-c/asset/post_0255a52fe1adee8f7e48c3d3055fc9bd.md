
## 3.4 The Conditional Operator ?:

The name of this operator causes it to be confused with the conditional operators that are discussed above in this chapter. However, this operator has its own specific form and purpose. According to its form, the operator takes three operands, which are separated by the two parts of the operator. The first operand is a conditional expression, and the second and third operands are expressions to be evaluated—the second for a true outcome for the conditional expression, and the third for a false outcome. The syntax of the Conditional Operator is shown below:

```
(conditional expression) ? (second expression) : (third expression)
```

When either the second or the third expression is evaluated, it produces a value that is assignable. Below is a sample program that uses examples of the Conditional Operator.

In the first use of the Conditional Operator, the value of x is less than that of y, so the sum of x + y, i.e., 3, is assigned to the variable z. In the second use, the value of x is greater than that of y, so the difference of x - y, i.e., 1, is assigned to z.

```
#include <iostream>
using namespace std;

int main () {
   int x = 1, y = 2, z;
   z = (x > y) ? x - y : x + y;
   cout << z << endl;
   x = 2; y = 1;
   z = (x > y) ? x - y : x + y;
   cout << z << endl;
   return 0;
}
```

When this program is run, the following two values are output to the user's display monitor.

3
1

## 3.5 The goto Statement

Do not use the goto statement—it will eventually lead your program into horrible problems in logic. See Edsger Dijkstra's article “Goto Considered Harmful” in the Communications of the Association for Computing Machinery in August, 1968. This brief article is considered to be the popular beginning of the Structured Programming movement, which has been superseded by the Object-Oriented Programming movement.

The goto statement was included in the C++ language so that any preexisting program that had been written in the C language could be recompiled and rerun successfully under C++ without having to be revised. This approach is informally known as “grandfathering.” An old program that utilizes outdated and obsolete features such as goto in a newer context is said to be “grandfathered.” You should not write new programs that use old features that need to be “grandfathered.”

## 3.6 Iterations: while, do, and for Statements

The primary purpose of while, do, and for statements is to provide for iteration or repetition of a subordinate scope within a programmed function. The iteration or repetition is often called a loop. The term “loop” describes the run-time activity of these statements, which is to execute repetitiously while the condition in the conditional clause evaluates to true, and terminating when the condition evaluates to false. This purpose is different from that of the if statement. However, there is some similarity in their form. All of these statements contain a conditional clause that is evaluated to determine whether or not to continue executing the scope of the iteration. The available conditional clauses are of the same types that are available for if statements, and they include simple conditionals, including abbreviated conditionals and arithmetic expressions (including calls to functions), and compound conditionals. The scope of the iteration is enclosed in curly brackets if it is composed of several C++ statements, or it is not so enclosed if it contains only one statement within its scope. Note that one special case of the for statement allows its subordinate scope to contain no statements at all.

### 3.6.1 The while Statement

The while statement is the simplest of these iterative statements and will be discussed first. The do statement includes the while statement and is only slightly more complex. The most complex of these statements is the for statement. Each of these statements will be discussed in turn.

The general form of the while statement is shown below.

```
while (conditional clause)
{ // scope to be iterated }
```

The conditional clause is the same type as the conditional clause in an if statement and is evaluated in the same way. This general format tells us that the conditional clause is evaluated and the decision is made whether or not to continue the iterative procedure before its scope is executed. The general form does not tell us much more about the operation of a while statement because this statement requires some setup that is accomplished by other code in advance. This will be illustrated in the examples below.

For all these examples, we will show some code that illustrates the calculation of the factorial of the integer 10. The factorial of a positive integer is calculated by multiplying that integer by all of its positive predecessors. Thus, the factorial of 10 is equal to 1*2*3*4*5*6*7*8*9*10, which equals 3,628,800.

The first example uses a simple while statement to perform the calculation iteratively. The initial setup requires the declaration of two variables, one to count the number of multiplication operations and the other to hold the product. The counter variable will be initialized to a value of 1 because it will also be used as the multiplier in the iterative operation. The product will be set to a value of 1 to provide the basis for the successive multiplications. Also, the program will display the finished value of the factorial of 10 to the user's terminal.

```
#include <iostream>
using namespace std;
int main ()
{
  int counter = 1, product = 1;
  while ( counter <= 10)
  {
    product *= counter;
    ++counter;
  }
  cout << "The Value of the factorial of 10 is " << product << endl;
  return 0;
}
```

The output displayed from running the program is

The value of the factorial of 10 is 3,628,800

In this program, we see that the **counter** variable is incremented within the scope of the **while** following the accumulation of the product. This sequencing allows us to program the increment as a pre-increment, but it also requires the scope to be enclosed in curly brackets because it contains two statements. While the value of the variable **counter** remains in the range from 1 through 10 inclusive, the program will continue to execute the scope of the **while** statement. When the value of the variable **counter** advances to 11, the conditional expression (**counter <= 10**) is found to be **false** and the execution of the program passes to the following statement, which displays the current value of the variable **product**.

We can streamline the above program a little bit so that the scope of the **while** does not require the curly brackets. If the value of the **counter** variable is post-incremented, the post-increment can be done on the preceding statement where the product is calculated and the pre-increment statement can be discarded, like this:

```
#include <iostream>
using namespace std;
int main () {
int counter = 1, product = 1;
while ( counter <= 10)
product *= counter++;
cout << "The value of the factorial of 10 is " << product << endl;
return 0;
}
```

The output displayed from running the program is

The value of the factorial of 10 is 3,628,800

We can make one more improvement to this program by initializing the counter variable to 0. When this is done, we can pre-increment the value of the variable counter before the multiply-and-assign operation is done. When these changes are made, we need to change the conditional clause of the while statement to test for (counter < 10). If we do not make this change, the value of the product will be the factorial of 11. This is because the value of the variable counter will be incremented within the scope of the while following the point where it was tested within the conditional clause. See the revised program code below.

```
#include <iostream>
using namespace std;

int main ( ) {
int counter = 0, product = 1;
while ( counter < 10)
product *= ++counter;
cout << "The value of the factorial of 10 is " << product << endl;
return 0;
}
```

The output displayed from running the program is

The value of the factorial of 10 is 3,628,800

We should also notice that the value of the variable counter is equal to 10 when it leaves the scope of the while in this program. This allows us to include the variable counter in the program's display statement as shown below.

```
cout << "The value of the factorial of " << counter << " is "
<< product << endl;
```
