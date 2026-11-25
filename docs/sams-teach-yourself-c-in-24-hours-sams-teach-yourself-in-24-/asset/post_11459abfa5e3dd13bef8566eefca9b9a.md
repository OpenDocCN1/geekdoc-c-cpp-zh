
Here's a while loop that displays the numbers 0 through 99:

```
int x = 0;
while (x < 100)
{
    std::cout << x << " \n";
    x++;
}
```

The while keyword is followed by an expression within parentheses. This statement does not end in a semicolon. The statements inside the loop are a block statement surrounded by { and } braces.

The loop has the conditional expression x < 100. Each time that x is less than 100, the body of the loop is executed, and the value of x is displayed.

When x is equal to 100, the loop ends.

Without the x++ increment statement, the value of x would remain 0, and the loop would never end. This is called an infinite loop.

The Thirteens program in Listing 6.1 uses a while loop to display all multiples of 13 lower than 500.

### LISTING 6.1 The Full Text of Thirteens.cpp

```
1: #include <iostream>
2:
3: int main()
4: {
5:    int counter = 0;
6:
7:   while (counter < 500)
8:   {
9:      counter++;
10:     if (counter % 13 == 0)
11:     {
12:        std::cout << counter << " ";
13:     }
14:   }
15:
16:   std::cout << "\n";
17:   return 0;
18: }
```

This program produces the following output:

```
13 26 39 52 65 78 91 104 117 130 143 156 169 182 195
208 221 234 247 260 273 286 299 312 325 338 351 364
377 390 403 416 429 442 455 468 481 494
```

The Thirteens program demonstrates the fundamentals of the while loop. A condition is tested and the body of the while loop is executed while it is true. The condition tested on line 7 is whether the counter variable is less than 500. If the condition is true, the body of the loop is executed.

On line 9, the counter is incremented. On line 10, an if statement checks whether the current value of counter is evenly divisible by 13. If it is, the value is displayed.

The conditional on line 7 is false when counter is no longer less than 500, causing the while loop to end. Program execution skips lines 8–14 and continues with line 16.

## Breaking Out of Loops

The break statement causes a loop to end immediately, instead of waiting for its condition to be false. This statement is demonstrated in the Fourteens program in Listing 6.2, which displays the first 20 multiples of 14.

### LISTING 6.2 The Full Text of Fourteens.cpp

```
1: #include <iostream>
2:
3: int main()
4: {
5:     int counter = 0;
6:     int multiples = 0;
7:
8:     while (true)
9:     {
10:         counter++;
11:         if (counter % 14 == 0)
12:         {
13:             std::cout << counter << " ";
14:             multiples++;
15:         }
16:         if (multiples > 19)
17:         {
18:             break;
19:         }
20:     }
21:
22:     std::cout << "\n";
23:     return 0;
24: }
```

This program produces the expected output:

14 28 42 56 70 84 98 112 126 140 154 168 182 196 210 224
238 252 266 280

This program is similar to the Thirteens program. A counter variable is incremented from 0 upward, and every time the variable is evenly divisible by 14 (line 11), its value is displayed.

The while conditional in line 8 of the program has an unusual conditional expression:
while (true)

Because a while loop executes as long as its condition is true, this loop is designed to loop forever.

The break statement in line 18 is what causes the loop to end. A multiples variable tracks the number of times a multiple of 14 has been displayed. When this variable exceeds 19, break ends the loop.

> Infinite loops such as while(true) can cause a program to run forever if the exit condition is never reached. Press Ctrl+C to end execution of a program that isn't ending on its own. Use while(true) with care and test the code thoroughly.

## Continuing to the Next Loop

A continue statement is another way to alter the performance of a loop. When a continue is encountered within a loop, the execution skips all remaining statements and begins a new iteration of the loop.

The Fifteens program in Listing 6.3 displays the first 20 multiples of 15 using a continue statement inside the while loop.

### LISTING 6.3 The Full Text of Fifteens.cpp

```
1: #include <iostream>
2:
3: int main()
4: {
5:     int counter = 0;
6:     int multiples = 0;
7:
8:     while (multiples < 19)
9:     {
10:        counter++;
11:        if (counter % 15 != 0)
12:        {
13:            continue;
14:        }
15:        std::cout << counter << " ";
16:        multiples++;
17:    }
18:
19:    std::cout << "\n";
20:
21:    return 0;
}
```

Here's the program's output:

```
15 30 45 60 75 90 105 120 135 150 165 180 195
210 225 240 255 270 285
```

The Fifteens project uses a while loop to iterate through a counter variable, like the preceding two projects of the hour. The while statement in line 8 causes the loop to keep going until 20 multiples of 15 have been displayed.

The counter variable is incremented in line 10.

An if statement in line 11 tests whether the counter variable is not evenly divisible by 15. If this condition is true, the continue statement in line 13 is executed, and the rest of the loop is skipped. Execution of the program resumes with line 8.

If the counter variable is evenly divisible by 15, continue is ignored and lines 15–16 of the loop are executed. The value of counter is displayed and the multiples variable is incremented.

As loops demonstrate, C++ often offers several different ways to accomplish the same task. As long as the program that you write does what's needed, you can choose the technique that you prefer.

## do-while Loops

The while loop tests a conditional expression before executing the statements in the loop. If the condition is never true, the statements never execute.

A loop can test the condition at the end of the loop with the do-while statement.

Consider the following loop:

```
int x = 60;
do
{
    std::cout << x << "\n";
    x++;
} while ( x < 50 );
```

This loop's conditional only is true when x < 50. Because x begins with an initial value of 60, this condition is never met.

In spite of this, the body of the loop executes once and the x value of 60 is displayed. This occurs because the do-while loop does not consider the condition for the first time until after the loop's statements are executed.

A do-while loop always executes the body at least once.

The Badger program in Listing 6.4 uses one of these loops to display a word a user-selected number of times.

### LISTING 6.4 The Full Text of Badger.cpp

```
1: #include <iostream>
2:
3: int main()
4: {
5: int badger;
6: std::cout << "How many badgers? ";
7: std::cin >> badger;
8:
9: do
10: {
11: std::cout << "Badger ";
12: badger--;
13: } while (badger > 0);
14:
15: std::cout << "\n";
16: return 0;
17: }
```

When you run the program, it asks the question “How many badgers?” and displays the word Badger that many times.

How many badgers? 5
Badger Badger Badger Badger Badger

Run this program a second time and enter 0. You will see this output:

How many badgers? 0
Badger

The user is prompted for a starting value on line 7, which is stored in the integer variable badger. In the do-while loop, the body of the loop is entered before the condition is tested, and therefore guaranteed to be executed at least once. On line 11, the word “Badger” is displayed, on line 12 the counter is decremented, and on line 13 the condition is tested. If the condition is true, execution jumps to the top of the loop on line 11; otherwise, it falls through to line 15.

The continue and break statements work in a do-while loop exactly as they do in a while loop. The only difference between a while loop and a do-while loop is when the condition is tested.

## for Loops

When programming loops, you often find yourself setting up a counter variable, testing to see whether the counter meets a condition and changing the variable’s value each time through the loop, as in this sample while loop:

```
int x = 0;
while (x < 13)
{
  std::cout << "X";
  x++;
}
std::cout << "\n";
```

This code displays an "X" 13 times on one line of output.

A for loop is a sophisticated loop that combines all three of these steps together into a single statement. The statement consists of the keyword for followed by a pair of parentheses. Within the parentheses are three statements separated by semicolons:

- The initialization of the counter
- The conditional test
- The change to the counter

The following code rewrites the preceding while loop to produce the same output:

```
for (int x = 0; x < 13; x++)
{
  std::cout << "X";
}
std::cout << "\n";
```

The first section of a for loop is the initialization. Any C++ statement can be put here, but typically it is used to create and initialize a counter variable.

The second section is the test, which can be any legal C++ expression. This serves the same purpose as the condition in a while or do-while loop.

The third section is the action that changes the counter. This typically is a statement that increments or decrements the counter's value, but any legal C++ statement can be used here.

The MultTable program in Listing 6.5 creates a multiplication table for a user-selected number. The first 10 multiples of that number are displayed using a for loop.

### LISTING 6.5 The Full Text of MultTable.cpp

```
1: #include <iostream>
2:
3: int main()
4: {
5:   int number;
6:   std::cout << "Enter a number: ";
7:   std::cin >> number;
8:
9:   std::cout << "\nFirst 10 Multiples of " << number << "\n";
10:
11:   for (int counter = 1; counter < 11; counter++)
```
