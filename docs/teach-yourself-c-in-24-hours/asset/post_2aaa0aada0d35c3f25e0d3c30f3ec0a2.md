
### LISTING 6.4 The Full Text of Badger.cpp

```
1: #include <iostream>
2:
3: int main()
4: {
5:   int badger;
6:   std::cout << "How many badgers? ";
7:   std::cin >> badger;
8:
9:   do
10:  {
11:    std::cout << "Badger ";
12:    badger--;
13:  } while (badger > 0);
14:
15:  std::cout << "\n";
16:  return 0;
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

This code displays an "X" 10 times on one line of output.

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

### LISTING 6.5 Continued

```
12: {
13:     std::cout << number * counter << " ";
14: }
15: std::cout << "\n";
16:
17:     return 0;
18: }
```

Here's sample output for the user input 11:

Enter a number: 11
The First 10 Multiples of 11:
11 22 33 44 55 66 77 88 99 110

The for statement on line 11 combines on one line the initialization of the integer variable counter, the test that counter is less than 11, and the action to increment to counter all into one line. The body of the for statement is line 13.

> A common mistake is using a comma (,) instead of a semicolon (;) to separate the sections of a for statement, which results in a compiler error. Another common mistake is to place a semicolon (;) after the closing parenthesis of the for statement. This makes the loop do nothing but loop. Because there are times it makes sense to do this, the compiler does not report an error.

## Advanced for Loops

A for loop can be powerful and flexible. It is not uncommon to initialize more than one variable, test a compound logical expression, and execute more than one statement.

When the initialization and action sections contain more than one statement, they are separated by commas. Here's an example:

```
for (int x = 0, y = 0; x < 10; x++, y++)
{
    std::cout << x * y << "\n";
}
```

This loop has an initialization section that sets up two integer variables: x and y. Take note of the comma between the two declarations.

The loop's test section tests whether x < 10.

The loop's action section increments both integer variables, using a comma between the statements.

The body of the loop displays the product of multiplying the variables together.

Each section of a for loop also can be empty. The semicolons are still there to separate sections, but some of them contain no code. Here's an example:

```
int x = 0;
int y = 0;
for ( ; x < 10; x++, y++)
{
    std::cout << x * y << "\n";
}
```

## Nested Loops

Loops can be nested with one loop sitting in the body of another. The inner loop will be executed in its entirety for every execution of the outer loop.

The BoxMaker program in Listing 6.6 uses one for loop nested inside another to display a box made of a user-selected character with user-selected height and width.

### LISTING 6.6 The Full Text of BoxMaker.cpp

```
1: #include <iostream>
2:
3: int main()
4: {
5:     int rows, columns;
6:     char character;
7:
8:     std::cout << "How many rows? ";
9:     std::cin >> rows;
10:   std::cout << "How many columns? ";
11:   std::cin >> columns;
12:   std::cout << "What character to display? ";
13:   std::cin >> character;
14:
15:   std::cout << "\n";
16:   for (int i = 0; i < rows; i++)
17:   {
18:       for (int j = 0; j < columns; j++)
19:       {
20:           std::cout << character;
21:       }
22:       std::cout << "\n";
23:   }
24:
25:   return 0;
26: }
```

When you run the program, you are asked to select the row and column width of the rectangle. Next, you're asked what character to use when drawing the box.

Here's output for a 10-by-15 rectangle made up of asterisks:

```
How many rows? 10
How many columns? 15
What character? *
***************
***************
***************
***************
***************
***************
***************
***************
***************
***************
```

```
**********
**********
**********
**********
**********
**********
**********
```

The first for loop, on line 16, initializes a counter named i to 0 and then the body of the loop is run.

On line 18, the first line of the outer for loop, there's an inner for loop established. This loop initializes a counter named j to 0, and the body of the inner for loop is executed. On line 20, the chosen character is printed, and control returns to the header of the inner for loop.

The inner for loop is only one statement (the displaying of the character). The condition is tested (j < columns); if it evaluates to true, j is incremented and the next character is displayed. This continues until j equals the number of columns.

When the inner for loop fails its test, in the preceding example after 15 asterisks are printed, execution falls through to line 22, and a new line is printed. The outer for loop now returns to its header, where its condition (i < rows) is tested. If this evaluates to true, i is incremented and the body of the loop is executed.

In the second iteration of the outer for loop, the inner for loop is started over. Thus, j is reinitialized to 0, and the entire inner loop is run again.

When you use a nested loop, the inner loop is executed for each iteration of the outer loop. Therefore, the character is printed columns times for each row.

## switch Statements

When you use a series of if or if-else conditionals on the same variable, your C++ code can become excessively confusing and cumbersome. An alternative is to use switch, a conditional that tests one expression for multiple values to decide which of several blocks of code to execute.

A switch statement consists of the keyword switch followed by an expression to test, one or more case sections with possible values of that expression, and possibly a default section when no case matches.

The following switch statement displays a singular or plural ending to the word “zombie,” depending on how many zombies you have killed:

```
std::cout << "You have killed " << zombies << " zombie";
switch (zombies)
{
```
