
The variable residue will end up with the value 4, the number left after dividing 19 by 5. To calculate how many cookies each child receives, you just need to use division, as in the statement:

```
each = cookies / children;
```

## Modifying a Variable

It's often necessary to modify the existing value of a variable, such as by incrementing it or doubling it. You could increment a variable called count using the statement:

```
count = count + 5;
```

This simply adds 5 to the current value stored in count and stores the result back in count, so if count started out as 10, it would end up as 15.

You also have an alternative, shorthand way of writing the same thing in C++:

```
count += 5;
```

This says, “Take the value in count, add 5 to it, and store the result back in count.” We can also use other operators with this notation. For example,

```
count *= 5;
```

has the effect of multiplying the current value of count by 5 and storing the result back in count. In general, you can write statements of the form,

```
lhs op = rhs;
```

lhs stands for any legal expression for the left-hand side of the statement and is usually (but not necessarily) a variable name. rhs stands for any legal expression on the right-hand side of the statement. op is any of the following operators:

| + | - | |
|---|---|---|
| * | / | % |
| << | >> | |
| & | ^ | |

You have already met the first five of these operators, and you’ll see the others, which are the shift and logical operators, later in this chapter.

The parentheses around `rhs` imply that this expression is evaluated first, and the result becomes the right operand for `op`.

This means that you can write statements such as:

```
a /= b + c;
```

This will be identical in effect to this statement:

```
a = a / (b + c);
```

Thus, the value of `a` will be divided by the sum of `b` and `c`, and the result will be stored back in `a`.

## The Increment and Decrement Operators

This section introduces some unusual arithmetic operators called the increment and decrement operators. You will find them to be quite an asset once you get further into applying C++ in earnest.

These are unary operators that you use to increment or decrement the value stored in a variable that holds an integral value. For example, assuming the variable `count` is of type `int`, the following three statements all have exactly the same effect:

```
count = count + 1;   count += 1;   ++count;
```

They each increment the variable `count` by 1. The last form, using the increment operator, is clearly the most concise.

The increment operator not only changes the value of the variable to which you apply it, but also results in a value. Thus, using the increment operator to increase the value of a variable by 1 can also appear as part of a more complex expression. If incrementing a variable using the `++` operator, as in `++count`, is contained within another expression, then the action of the operator is to first increment the value of the variable and then use the incremented value in the expression. For example, suppose `count` has the value 5, and you have defined a variable `total` of type `int`. Suppose you write the following statement:

```
total = ++count + 6;
```

This results in `count` being incremented to 6, and this result is added to 6, so `total` is assigned the value 12.

So far, you have written the increment operator, `++`, in front of the variable to which it applies. This is called the prefix form of the increment operator. The increment operator also has a postfix form, where the operator is written after the variable to which it applies; the effect of this is slightly different. The variable to which the operator is incremented only after its value has been used in context. For example, reset `count` to the value 5 and rewrite the previous statement as:

```
total = count++ + 6;
```

Then `total` is assigned the value 11, because the initial value of `count` is used to evaluate the expression before the increment by 1 is applied. The preceding statement is equivalent to the two statements:

```
total = count + 6;
++count;
```

The clustering of `**++**` signs in the preceding example of the postfix form is likely to lead to confusion. Generally, it isn't a good idea to write the increment operator in the way that I have written it here. It would be clearer to write:

```
total = 6 + count++;
```

Where you have an expression such as `a+++ b`, or even `a++++b`, it becomes less obvious what is meant or what the compiler will do. They are actually the same, but in the second case, you might really have meant `a + ++b`, which is different. It evaluates to one more than the other two expressions.

Exactly the same rules that I have discussed in relation to the increment operator apply to the decrement operator, `--`. For example, if `count` has the initial value 5, then the statement

```
total = --count + 6;
```

results in `total` having the value 10 assigned, whereas,

```
total = 6 + count--;
```

sets the value of `total` to 11. Both operators are usually applied to integers, particularly in the context of loops, as you will see in Chapter 3. You will see in later chapters that they can also be applied to other data types in C++, notably variables that store addresses.

## TRY IT OUT The Comma Operator

The comma operator allows you to specify several expressions where normally only one might occur. This is best understood by looking at an example that demonstrates how it works:

```
// Ex2_06.cpp
// Exercising the comma operator
#include <iostream>
using std::cout;
using std::endl;
int main()
{
   long num1(0L), num2(0L), num3(0L), num4(0L);
   num4 = (num1 = 10L, num2 = 20L, num3 = 30L);
   cout << endl
      << "The value of a series of expressions "
<< " is the value of the rightmost: "
<< num4;
cout << endl;
return 0;
}
```

## How It Works

If you compile and run this program you will get this output:

> The value of a series of expressions is the value of the rightmost: 30

This is fairly self-explanatory. The first statement in main() creates four variables, num1 through num4, and initializes them to zero using functional notation. The variable num4 receives the value of the last of the series of three assignments, the value of an assignment being the value assigned to the left-hand side. The parentheses in the assignment for num4 are essential. You could try executing this without them to see the effect. Without the parentheses, the first expression separated by commas in the series will become:

```
num4 = num1 = 10L
```

So, num4 will have the value 10L.

Of course, the expressions separated by the comma operator don't have to be assignments. You could equally well write the following statements:

```
long num1(1L), num2(10L), num3(100L), num4(0L);
num4 = (++num1, ++num2, ++num3);
```

The effect of the assignment statement will be to increment the variables num1, num2, and num3 by 1, and to set num4 to the value of the last expression, which will be 101L. This example is aimed at illustrating the effect of the comma operator and is not an example of how to write good code.

## The Sequence of Calculation

So far, I haven't talked about how you arrive at the sequence of calculations involved in evaluating an expression. It generally corresponds to what you will have learned at school when dealing with basic arithmetic operators, but there are many other operators in C++. To understand what happens with these, you need to look at the mechanism used in C++ to determine this sequence. It's referred to as operator precedence.

## Operator Precedence

Operator precedence orders the operators in a priority sequence. In any expression, operators with the highest precedence are always executed first, followed by operators with the next highest precedence, and so on, down to those with the lowest precedence of all. The precedence of the operators in C++ is shown in the following table.

| OPERATORS | ASSOCIATIVITY |
|---|---|
| :: | Left |
| () [] -> . | Left |
| ! ~ +(unary) -(unary) ++ -- &(unary) *(unary) (typecast) static_cast const_cast dynamic_cast reinterpret_cast sizeof new delete typedef decltype | Right |
| .*(unary) ->* | Left |
| * / % | Left |
| + - | Left |
| << >> | Left |
| <<= >>= | Left |
| == != | Left |
| & | Left |
| ^ | Left |
| | | Left |
| && | Left |
| || | Left |
| ?:(conditional operator) | Right |
| = *= /= %= += -= &= ^= |= <<= >>= | Right |
| , | Left |

There are a lot of operators here that you haven't seen yet, but you will know them all by the end of the book. Rather than spreading them around, I have put all the C++ operators in the precedence table so that you can always refer back to it if you are uncertain about the precedence of one operator relative to another.

Operators with the highest precedence appear at the top of the table. All the operators that appear in the same cell in the table have equal precedence. If there are no parentheses in an expression, operators with equal precedence are executed in a sequence determined by their associativity. Thus, if the associativity is "left," the left-most operator in an expression is executed first, progressing through the expression to the right-most. This means that an expression such as a + b + c + d is executed as though it was written (((a + b) + c) + d) because binary + is left-associative.
