
## DISPLAY 2.11 A while Loop

```cpp
#include <iostream>
using namespace std;
int main( )
{
    int count_down;
    cout << "How many greetings do you want? ";
    cin >> count_down;
    while (count_down > 0)
    {
        cout << "Hello ";
        count_down = count_down - 1;
    }
    cout << endl;
    cout << "That's all!\n";
    return 0;
}
```

### Sample Dialogue 1

How many greetings do you want? 3
Hello Hello Hello
That's all!

### Sample Dialogue 2

How many greetings do you want? 1
Hello
That's all!

### Sample Dialogue 3

How many greetings do you want? 0
That's all!

The loop body is executed zero times.

```cpp
cout << "Hello ";
count_down = count_down - 1;
```

Therefore, every time the loop body is repeated, "Hello " is output and the value of the variable count_down is decreased by one. After the computer repeats the loop body three times, the value of count_down is decreased to 0

## DISPLAY 2.12 Syntax of the while Statement

```cpp
while ( Boolean_Expression )
{
   Statement_1
   Statement_2
   ...
   Statement_Last
}
```

![](img/298fcbdcc3d8829b3c53e1cb0b8e9bd9_116_0.png)

```cpp
while ( Boolean_Expression )
   Statement
```

and the program in Display 2.11 and the Boolean expression in parentheses are no longer satisfied. So, this `while` statement ends after repeating the loop body three times.

The syntax for a `while` statement is given in Display 2.12. The `Boolean_Expressions` allowed are exactly the same as the Boolean expressions allowed in an `if-else` statement. Just as in `if-else` statements, the Boolean expression in a `while` statement must be enclosed in parentheses. In Display 2.12 we have given the syntax templates for two cases: the case when there is more than one statement in the loop body and the case when there is just a single statement in the loop body. Note that when there is only a single statement in the loop body, you need not include the braces { and }.

Let's go over the actions performed by a `while` statement in greater detail. When the `while` statement is executed, the first thing that happens is that the Boolean expression following the word `while` is checked. It is either true or false. For example, the comparison

```cpp
count_down > 0
```

is true if the value of `count_down` is positive. If it is false, then no action is taken and the program proceeds to the next statement after the `while` statement. If the comparison is true, then the entire body of the loop is executed. At least one of the expressions being compared typically contains something that might be changed by the loop body, such as the value of `count_down` in the `while` statement in Display 2.11. After the body of the loop is executed, the comparison is again checked. This process is repeated again and again as long as the comparison continues to be true. After each iteration of the loop body, the comparison is again checked and if it is true, then the entire loop body is executed again. When the comparison is no longer true, the `while` statement ends.

The first thing that happens when a while statement is executed is that the Boolean expression is checked. If the Boolean expression is not true when the while statement begins, then the loop body is never executed. That is exactly what happens in Sample Dialogue 3 of Display 2.11. In many programming situations you want the possibility of executing the loop body zero times. For example, if your while loop is reading a list consisting of all the failing scores on an exam and nobody failed the exam, then you want the loop body to be executed zero times.

As we just noted, a while loop might execute its loop body zero times, which is often what you want. If, on the other hand, you know that under all circumstances you loop body should be executed at least one time, then you can use a do-while statement. A do-while statement is similar to a while statement except that the loop body is always executed at least once. The syntax for a do-while statement is given in Display 2.13. A program with a sample do-while loop is given in Display 2.14. In that do-while loop, as in any do-while loop, the first thing that happens is that the statements in the loop body are executed. After that first iteration of the loop body, the do-while statement behaves the same as a while loop. The Boolean expression is checked. If the Boolean expression is true, the loop body is executed again, the Boolean expression is checked again, and so forth.

## Increment and Decrement Operators

We discussed binary operators in the section entitled “Arithmetic Operators and Expressions.” Binary operators have two operands. Unary operators have only one operand. You already know of two unary operators, + and -, as used in the expressions +7 and -7. The C++ language has two other very common unary operators, ++ and --. The ++ operator is called the increment operator

## DISPLAY 2.13 Syntax of the do-while Statement

```
A Loop with Several Statements:
1 do
2 {
3 Statement_1
4 Statement_2
5 ...
6 Statement_Last
7 } while (Boolean_Expression);
body

A Loop Body with a Single Statement:
8 do
9 Statement
10 while (Boolean_Expression);
body
Do not forget the final semicolon.
```

## DISPLAY 2.14 A do-while Loop

```cpp
#include <iostream>
using namespace std;
int main( )
{
    char ans;
    do
    {
        cout << "Hello\n";
        cout << "Do you want another greeting?\n"
            << "Press y for yes, n for no, and then press return:\n"
            << "and then press return: ";
        cin >> ans;
    } while (ans == 'y' || ans == 'Y');
    cout << "Good-Bye\n";
    return 0;
}
```

### Sample Dialogue

Hello
Do you want another greeting?
Press y for yes, n for no, and then press return: y
Hello
Do you want another greeting?
Press y for yes, n for no, and then press return: Y
Hello
Do you want another greeting?
Press y for yes, n for no, and then press return: n
Good-Bye

and the -- operator is called the decrement operator. They are usually used with variables of type int. If n is a variable of type int, then n++ increases the value of n by one and n-- decreases the value of n by one. So n++ and n-- (when followed by a semicolon) are executable statements. For example, the statements

```cpp
int n = 1, m = 7;
n++;
cout << "The value of n is changed to " << n << endl;
m--;
cout << "The value of m is changed to " << m << endl;
```

yield the following output:

```
The value of n is changed to 2
The value of m is changed to 6
```

And now you know where the “+” came from in the name “C++.”

Increment and decrement statements are often used in loops. For example, we used the following statement in the while loop in Display 2.11:

```cpp
count_down = count_down - 1;
```

However, most experienced C++ programmers would use the decrement operator rather than the assignment statement, so the entire while loop would read as follows:

```cpp
while (count_down > 0)
{
    cout << "Hello ";
    count_down--;
}
```

## PROGRAMMING EXAMPLE Charge Card Balance

Suppose you have a bank charge card with a balance owed of $50 and suppose the bank charges you 2% per month interest. How many months can you let pass without making any payments before your balance owed will exceed $100? One way to solve this problem is to simply read each monthly statement and count the number of months that go by until your balance reaches $100 or more. Better still, you can calculate the monthly balance with a program rather than waiting for the statements to arrive. In this way you will obtain an answer without having to wait so long (and without endangering your credit rating).

After one month the balance would be $50 plus 2% of $50, which is $51.

After two months the balance would be $51 plus 2% of $51, which is $52.02.

After three months the balance would be $52.02 plus 2% of $52.02, and so on. In general, each month the balance increases by 2%. The program could keep track of the balance by storing it in a variable called balance. The change in the value of balance for one month can be calculated as follows:

```cpp
balance = balance + 0.02 * balance ;
```

If we repeat this action until the value of balance reaches (or exceeds) 100.00 and we count the number of repetitions, then we will know the number of months it will take for the balance to reach 100.00. To do this, we need another variable to count the number of times the balance is changed. Let us call this new variable count. The final body of our while loop will thus contain the following statements:
