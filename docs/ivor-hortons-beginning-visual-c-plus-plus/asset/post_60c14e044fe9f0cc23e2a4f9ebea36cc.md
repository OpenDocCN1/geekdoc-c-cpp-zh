
<< " eggs." << endl;
// Code to do something with count...
break;
default:
cout << endl << "You entered a wrong number, try raw eggs." << endl;
break;
}

Because it is possible that the count variable may not get initialized within the block for the switch, you get the following error:

```
error C2360: initialization of 'count' is skipped by 'case' label
```

You can fix this by writing it as:

```
switch(choice)
{
case 1:
{
int count = 2;
cout << "Boil " << count
<< " eggs." << endl;
// Code to do something with count...
break;
}
default:
cout << endl << "You entered a wrong number, try raw eggs." << endl;
break;
}
```

If the value of choice doesn't correspond with any of the case values specified, the statements preceded by the default label are executed. A default case isn't essential. In its absence, if the value of the test expression doesn't correspond to any of the cases, the switch is exited, and the program continues with the next statement after the switch.

## TRY IT OUT Sharing a Case

Each of the expressions that you specify to identify the cases in a switch statement must be constant expressions that can be evaluated at compile time and must evaluate to a unique integer value. The reason that no two case values can be the same is that the compiler would have no way of knowing which case statement should be executed for that particular value; however, different cases don't need to have a unique action. Several cases can share the same action, as shown here.

```
// Ex3_06.cpp
// Multiple case actions
#include <iostream>
using std::cin;
using std::cout;
using std::endl;

int main()
{
  char letter(0);
  cout << endl
       << "* Enter a small letter: ";
  cin >> letter;

  switch(letter*(letter >= 'a' && letter <= 'z'))
  {
    case 'a': case 'e': case 'i': case 'o': case 'u':
      cout << endl << "You entered a vowel.";
      break;

    case 0:
      cout << endl << "That is not a small letter.";
      break;

    default: cout << endl << "You entered a consonant.";
  }

  cout << endl;
  return 0;
}
```

code snippet Ex3_06.cpp

## How It Works

In this example, you have a more complex expression in the switch. If the character entered isn't a lowercase letter, the expression

(letter >= 'a' && letter <= 'z')

results in the value false; otherwise it evaluates to true. Because letter is multiplied by this expression, the value of the logical expression is converted to an integer — 0 if the logical expression is false and 1 if it is true. Thus, the switch expression evaluates to 0 if a lowercase letter was not entered, and to the value of letter as it was. The statements following the case label case 0 are executed whenever the character code stored in letter does not represent a lowercase letter.

If a lowercase letter was entered, the switch expression evaluates to the same value as letter; so, for all values corresponding to vowels, the output statement following the sequence of case labels that have vowels as values is executed. The same statement executes for any vowel because when any of these case labels is chosen, successive statements are executed until the break statement is reached. You can see that a single action can be taken for a number of different cases by writing each of the case labels, one after the other, before the statements to be executed. If a lowercase letter that is a consonant is entered as program input, the default case label statement is executed.

## Unconditional Branching

The `if` statement provides you with the flexibility to choose to execute one set of statements or another, depending on a specified condition, so the statement execution sequence is varied, depending on the values of the data in the program. The `goto` statement, in contrast, is a blunt instrument. It enables you to branch to a specified program statement unconditionally. The statement to be branched to must be identified by a statement label, which is an identifier defined according to the same rules as a variable name. This is followed by a colon and placed before the statement requiring labeling. Here is an example of a labeled statement:

```
myLabel: cout << "myLabel branch has been activated" << endl;
```

This statement has the label `myLabel`, and an unconditional branch to this statement would be written as follows:

```
goto myLabel;
```

Whenever possible, you should avoid using `gotos` in your program. They tend to encourage convoluted code that can be extremely difficult to follow.

> **NOTE** Because the `goto` is theoretically unnecessary in a program — there’s always an alternative approach to using `goto` — a significant cadre of programmers say you should never use it. I don’t subscribe to such an extreme view. It is a legal statement, after all, and there are occasions when it can be convenient, such as when you must exit from a deeply nested set of loops (you learn about loops in the next section). I do, however, recommend that you only use it where you can see an obvious advantage over other options that are available; otherwise, you may end up with convoluted, error-prone code that is hard to understand and even harder to maintain.

## REPEATING A BLOCK OF STATEMENTS

The capability to repeat a group of statements is fundamental to most applications. Without this capability, an organization would need to modify the payroll program every time an extra employee was hired, and you would need to reload your favorite game every time you wanted to play. So, let’s first understand how a loop works.

### What Is a Loop?

A loop executes a sequence of statements until a particular condition is `true` (or `false`). You can already write a loop with the C++ statements that you have met so far. You just need an `if` and the dreaded `goto`. Look at the following example.

```
// Ex3_07.cpp
// Creating a loop with an if and a goto
#include <iostream>
using std::cin;
using std::cout;
using std::endl;

int main()
{
   int i(1), sum(0);
   const int max(10);

loop:
   sum += i;      // Add current value of i to sum
   if(++i <= max) // if(i+1 <= max)
      goto loop;  // Go back to loop until i = 11

   cout << endl
        << " sum = " << sum << endl
        << " i = " << i << endl;

   return 0;
}
```

code snippet Ex3_07.cpp

This example accumulates the sum of integers from 1 to 10. The first time through the sequence of statements, i has the initial value 1 and is added to sum, which starts out as zero. In the if, i is incremented to 2, and, as long as it is less than or equal to max, the unconditional branch to loop occurs, and the value of i, now 2, is added to sum. This continues with i being incremented and added to sum each time, until finally, when i is incremented to 11 in the if, the branch back is not executed. If you run this example, you get the following output:

```
sum = 55
i = 11
```

This shows quite clearly how the loop works; however, it uses a goto and introduces a label into the program, both of which you should avoid, if possible. You can achieve the same thing, and more, with the for statement, which is specifically for writing a loop.

## TRY IT OUT Using the for Loop

You can rewrite the last example using what is known as a for loop.

```
// Ex3_08.cpp
// Summing integers with a for loop
//#include <iostream>
using std::cin;
using std::cout;
using std::endl;

int main()
{
 int i(0), sum(0);
 const int max(10);
 for(int i = 1; i < max; i++) // Loop specification
   sum += i; // Loop statement
 cout << endl
   << " sum = " << sum << endl
   << " i = " << i << endl;
 return 0;
}
```

## How It Works

If you compile and run this, you get exactly the same output as the previous example, but the code is much simpler here. The conditions determining the operation of the loop appear in parentheses after the keyword for. There are three expressions that appear within the parentheses, separated by semicolons:

- The first expression executes once at the outset and sets the initial conditions for the loop. In this case, it sets i to 1.

- The second expression is a logical expression that determines whether the loop statement (or block of statements) should continue to be executed. If the second expression is true, the loop continues to execute; when it is false, the loop ends, and execution continues with the statement that follows the loop. In this case, the loop statement on the following line is executed as long as i is less than or equal to max.

- The third expression is evaluated after the loop statement (or block of statements) executes, and in this case increments i at each iteration. After this expression has been evaluated, the second expression is evaluated once more to see whether the loop should continue.

Actually, this loop is not exactly the same as the version in Ex3_07.cpp. You can demonstrate this if you set the value of max to 0 in both programs and run them again; then, you will find that the value of sum is 1 in Ex3_07.cpp and 0 in Ex3_08.cpp, and the value of i differs too. The reason for this is that the if version of the program always executes the loop at least once because you don't check the condition until the end. The for loop doesn't do this, because the condition is actually checked at the beginning.

The general form of the for loop is:

```
for (initializing_expression ; test_expression ; increment_expression)
loop_statement;
```

Of course, loop_statement can be a single statement, or a block of statements between braces. The sequence of events in executing the for loop is shown in Figure 3-3.
