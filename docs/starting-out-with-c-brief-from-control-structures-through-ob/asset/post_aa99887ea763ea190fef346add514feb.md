
## CHAPTER 5 Looping

| 5.1 The Increment and Decrement Operators | 5.7 Keeping a Running Total |
| --- | --- |
| 5.2 Introduction to Loops: | 5.8 Sentinels |
| 5.3 The while Loop | 5.9 Using a Loop to Read Data from a File |
| 5.4 Counters | 5.10 Focus on Software Engineering: Deciding Which Loop to Use |
| 5.5 The do-while Loop | 5.11 Nested Loops |
| 5.6 The for Loop | 5.12 Breaking Out of a Loop |
| | 5.13 The continue Statement |

### 5.1 The Increment and Decrement Operators

**CONCEPT:** ++ and -- are operators that add and subtract 1 from their operands.

To _increment_ a value means to increase it by one, and to _decrement_ a value means to decrease it by one. Both of the following statements increment the variable `num`:

```
num = num + 1;
num += 1;
```

And `num` is decremented in both of the following statements:

```
num = num - 1;
num -= 1;
```

C++ provides a set of simple unary operators designed just for incrementing and decrementing variables. The increment operator is ++ and the decrement operator is --. The following statement uses the ++ operator to increment num:

```
num++;
```

And the following statement decrements num:

```
num--;
```

> NOTE: The expression num++ is pronounced “num plus plus,” and num-- is pronounced “num minus minus.”

Our examples so far show the increment and decrement operators used in postfix mode, which means the operator is placed after the variable. The operators also work in prefix mode, where the operator is placed before the variable name:

```
++num;
--num;
```

In both postfix and prefix mode, these operators add 1 to or subtract 1 from their operand. Program 5-1 shows how they work.

### Program 5-1

```
1 // This program demonstrates the ++ and -- operators.
2 #include <iostream>
3 using namespace std;
4
5 int main()
6 {
7 int num = 4; // num starts out with 4.
8
9 // Display the value in num.
10 cout << "The variable num is " << num << endl;
11 cout << "I will now increment num.\n\n";
12
13 // Use postfix ++ to increment num.
14 num++;
15 cout << "Now the variable num is " << num << endl;
16 cout << "I will increment num again.\n\n";
17
18 // Use prefix ++ to increment num.
19 ++num;
20 cout << "Now the variable num is " << num << endl;
21 cout << "I will now decrement num.\n\n";
22
23 // Use postfix -- to decrement num.
24 num--;
25 cout << "Now the variable num is " << num << endl;
26 cout << "I will decrement num again.\n\n";
27
// Use prefix -- to decrement num.
--num;
cout << "Now the variable num is " << num << endl;
return 0;
}
```

### Program Output

The variable num is 4
I will now increment num.
Now the variable num is 5
I will increment num again.
Now the variable num is 6
I will now decrement num.
Now the variable num is 5
I will decrement num again.
Now the variable num is 4

### The Difference Between Postfix and Prefix Modes

In the simple statements used in Program 5-1, it doesn't matter if the increment or decrement operator is used in postfix or prefix mode. The difference is important, however, when these operators are used in statements that do more than just incrementing or decrementing. For example, look at the following lines:

```
num = 4;
cout << num++;
```

This cout statement is doing two things: (1) displaying the value of num, and (2) incrementing num. But which happens first? cout will display a different value if num is incremented first than if num is incremented last. The answer depends on the mode of the increment operator.

Postfix mode causes the increment to happen after the value of the variable is used in the expression. In the example, cout will display 4, then num will be incremented to 5. Prefix mode, however, causes the increment to happen first. In the following statements, num will be incremented to 5, then cout will display 5:

```
num = 4;
cout << ++num;
```

Program 5-2 illustrates these dynamics further:

### Program 5-2

```
// This program demonstrates the prefix and postfix
// modes of the increment and decrement operators.
#include <iostream>
using namespace std;

int main()
{
   int num = 4;

   cout << num << endl; // Displays 4
   cout << num++ << endl; // Displays 4, then adds 1 to num
   cout << num << endl; // Displays 5
   cout << ++num << endl; // Add 1 to num, then displays 6
   cout << endl; // Displays a blank line

   cout << num << endl; // Displays 6
   cout << --num << endl; // Displays 6, then subtracts 1 from num
   cout << num << endl; // Displays 5
   cout << --num << endl; // Subtract 1 from num, then displays 4

   return 0;
}
```

### Program Output

```
4
4
5
6
6
6
5
4
```

Let's analyze the statements in this program. In line 8, num is initialized with the value 4, so the cout statement in line 10 displays 4. Then, line 11 sends the expression num++ to cout. Because the ++ operator is used in postfix mode, the value 4 is first sent to cout, and then 1 is added to num, making its value 5.

When line 12 executes, num will hold the value 5, so 5 is displayed. Then, line 13 sends the expression ++num to cout. Because the ++ operator is used in prefix mode, 1 is first added to num (making it 6), and then the value 6 is sent to cout. This same sequence of events happens in lines 16 through 19, except the -- operator is used.

For another example, look at the following code:

```
int x = 1;
int y;
y = x++; // Postfix increment
```

The first statement defines the variable x (initialized with the value 1) and the second statement defines the variable y. The third does two things:

- It assigns the value of x to the variable y.
- The variable x is incremented.

The value that will be stored in y depends on when the increment takes place. Because the ++ operator is used in postfix mode, it acts after the assignment takes place. So, this code will store 1 in y. After the code has executed, x will contain 2. Let's look at the same code, but with the ++ operator used in prefix mode:

```cpp
int x = 1;
int y;
y = ++x; // Prefix increment
```

In the third statement, the ++ operator is used in prefix mode, so it acts on the variable x before the assignment takes place. So, this code will store 2 in y. After the code has executed, x will also contain 2.

### Using ++ and -- in Mathematical Expressions

The increment and decrement operators can also be used on variables in mathematical expressions. Consider the following program segment:

```cpp
a = 2;
b = 5;
c = a * b++;
cout << a << " " << b << " " << c;
```

In the statement c = a * b++, c is assigned the value of a times b, which is 10. The variable b is then incremented. The cout statement will display

2 6 10

If the statement were changed to read

```cpp
c = a * ++b;
```

The variable b would be incremented before it was multiplied by a. In this case c would be assigned the value of 2 times 6, so the cout statement would display

2 6 12

You can pack a lot of action into a single statement using the increment and decrement operators, but don't get too tricky with them. You might be tempted to try something like the following, thinking that c will be assigned 11:

```cpp
a = 2;
b = 5;
c = ++(a * b); // Error!
```

But this assignment statement simply will not work because the operand of the increment and decrement operators must be an lvalue. Recall from Chapter 2 that an lvalue identifies a place in memory whose contents may be changed. The increment and decrement operators usually have variables for their operands, but generally speaking, anything that can go on the left side of an = operator is legal.

### Using ++ and -- in Relational Expressions

Sometimes you will see code where the ++ and -- operators are used in relational expressions. Just as in mathematical expressions, the difference between postfix and prefix mode is critical. Consider the following program segment:

```cpp
x = 10;
if (x++ > 10)
cout << "x is greater than 10.\n";
```
