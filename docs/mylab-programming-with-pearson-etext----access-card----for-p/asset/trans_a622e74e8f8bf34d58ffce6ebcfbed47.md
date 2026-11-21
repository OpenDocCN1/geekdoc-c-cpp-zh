

yield the following output:

```
The value of n is changed to 2
The value of m is changed to 6
```

And now you know where the “++” came from in the name “C++.” Increment and decrement statements are often used in loops. For example, we used the following statement in the while loop in Display 2.12:

```
count_down = count_down - 1;
```

However, most experienced C++ programmers would use the decrement operator rather than the assignment statement, so the entire while loop would read as follows:

```
while (count_down > 0)
{
    cout << "Hello ";
    count_down--;
}
```

## 编程示例 信用卡余额

Suppose you have a bank charge card with a balance owed of $50 and suppose the bank charges you 2% per month interest. How many months can you let pass without making any payments before your balance owed will exceed $100? One way to solve this problem is to simply read each monthly statement and count the number of months that go by until your balance reaches $100 or more. Better still, you can calculate the monthly balances with a program rather than waiting for the statements to arrive. In this way you will obtain an answer without having to wait so long (and without endangering your credit rating).

After one month the balance would be $50 plus 2% of $50, which is $51. After two months the balance would be $51 plus 2% of $51, which is $52.02. After three months the balance would be $52.02 plus 2% of $52.02, and so on. In general, each month the balance increases by 2%. The program could keep track of the balance by storing it in a variable called balance. The change in the value of balance for one month can be calculated as follows:

```
balance = balance + 0.02 * balance;
```

If we repeat this action until the value of balance reaches (or exceeds) 100.00 and we count the number of repetitions, then we will know the number of months it will take for the balance to reach 100.00. To do this, we need another variable to count the number of times the balance is changed. Let us call this new variable count. The final body of our while loop will thus contain the following statements:

```
balance = balance + 0.02 * balance;
count++;
```

In order to make this loop perform correctly, we must give appropriate values to the variables balance and count before the loop is executed. In this case, we can initialize the variables when they are declared. The complete program is shown in Display 2.16.

## 陷阱 无限循环

A while loop or a do-while loop does not terminate as long as the Boolean expression after the word while is true. This Boolean expression normally contains a variable that will be changed by the loop body, and usually the value of this variable eventually is changed in a way that makes the Boolean expression false and therefore terminates the loop. However, if you make a mistake and write your program so that the Boolean expression is always true, then the loop will run forever. A loop that runs forever is called an infinite loop.

First let's describe a loop that does terminate. The following C++ code will write out the positive even numbers less than 12. That is, it will output the numbers 2, 4, 6, 8, and 10, one per line, and then the loop will end.

```
x = 2;
while (x != 12)
{
    cout << x << endl;
    x = x + 2;
}
```

The value of x is increased by 2 on each loop iteration until it reaches 12. At that point, the Boolean expression after the word while is no longer true, so the loop ends.

Now suppose you want to write out the odd numbers less than 12, rather than the even numbers. You might mistakenly think that all you need do is change the initializing statement to

```
x = 1;
```

but this mistake will create an infinite loop. Because the value of x goes from 11 to 13, the value of x is never equal to 12, so the loop will never terminate.

This sort of problem is common when loops are terminated by checking a numeric quantity using == or !=. When dealing with numbers, it is always safer to test for passing a value. For example, the following will work fine as the first line of our while loop:

```
while (x < 12)
```

With this change, x can be initialized to any number and the loop will still terminate.

A program that is in an infinite loop will run forever unless some external force stops it. Since you can now write programs that contain an infinite loop, it is a good idea to learn how to force a program to terminate. The method for forcing a program to stop varies from system to system. The keystrokes Control-C will terminate a program on many systems. (To type a Control-C, hold down the Control key while pressing the C key.)

## 显示 2.16 信用卡程序

```
#include <iostream>
using namespace std;
int main( )
{
   double balance = 50.00;
   int count = 0;
   cout << "This program tells you how long it takes\n"
        << "to accumulate a debt of $100, starting with\n"
        << "an initial balance of $50 owed.\n"
        << "The interest rate is 2% per month.\n";
   while (balance < 100.00)
   {
      balance = balance + 0.02 * balance;
      count++;
   }
   cout << "After " << count << " months.\n";
   cout.setf(ios::fixed);
   cout.setf(ios::showpoint);
   cout.precision(2);
   cout << "your balance due will be $" << balance << endl;
   return 0;
}
```

### 示例对话

> This program tells you how long it takes
> to accumulate a debt of $100, starting with
> an initial balance of $50 owed.
> The interest rate is 2% per month.
> After 36 months,
> your balance due will be $101.99

## 自测练习

- 28. What is the output produced by the following (when embedded in a correct program with x declared to be of type int)?
```
x = 10;
while (x > 0)
{
    cout << x << endl;
    x = x - 3;
}
```

- 29. What output would be produced in the previous exercise if the > sign were replaced with < ?

- 30. What is the output produced by the following (when embedded in a correct program with x declared to be of type int)?
```
x = 10;
do
{
    cout << x << endl;
    x = x - 3;
} while (x > 0);
```

- 31. What is the output produced by the following (when embedded in a correct program with x declared to be of type int)?
```
x = -42;
do
{
    cout << x << endl;
    x = x - 3;
} while (x > 0);
```

- 32. What is the most important difference between a while statement and a do-while statement?

- 33. What is the output produced by the following (when embedded in a correct program with x declared to be of type int)?
```
x = 10;
while (x > 0)
{
    cout << x << endl;
    x = x + 3;
}
```

- 34. Write a complete C++ program that outputs the numbers 1 to 20, one per line. The program does nothing else.

## 2.5 程序风格

> In matters of grave importance, style, not sincerity, is the vital thing.
> OSCAR WILDE, The Importance of Being Earnest

All the variable names in our sample programs were chosen to suggest their use. Our sample programs were laid out in a particular format. For example, the declarations and statements were all indented the same amount. These and other matters of style are of more than aesthetic interest. A program that is written with careful attention to style is easier to read, easier to correct, and easier to change.

### 缩进

A program should be laid out so that elements that are naturally considered a group are made to look like a group. One way to do this is to skip a line between parts that are logically considered separate. Indenting can also help to make the structure of the program clearer. A statement within a statement should be indented. In particular, if-else statements, while loops, and do-while loops should be indented either as in our sample programs or in some similar manner.

The braces {} determine a large part of the structure of a program. Placing each brace on a line by itself, as we have been doing, makes it easy to find the matching pairs. Notice that we have indented some pairs of braces. When one pair of braces is embedded in another pair, the embedded braces are indented more than the outer braces. Look back at the program in Display 2.16. The braces for the body of the while loop are indented more than the braces for the main part of the program.

There are at least two schools of thought on where you should place braces. The first, which we use in this book, is to reserve a separate line for each brace. This form is easiest to read. The second school of thought holds that the opening brace for a pair need not be on a line by itself. If used with care, this second method can be effective, and it does save space. The important point is to use a style that shows the structure of the program. The exact layout is not precisely dictated, but you should be consistent within any one program.

### 注释

In order to make a program understandable, you should include some explanatory notes at key places in the program. Such notes are called comments. C++ and most other programming languages have provisions for including such comments within the text of a program. In C++ the symbols // are used to indicate the start of a comment. All of the text between the // and the end of the line is a comment. The compiler simply ignores anything that

