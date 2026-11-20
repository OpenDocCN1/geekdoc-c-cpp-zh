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

+   - The initialization of the counter
+   - The conditional test
+   - The change to the counter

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

# LISTING 6.5 The Full Text of MultTable.cpp

```
1: #include <iostream>
2:
3: int main()
4: {
5:     int number;
6:     std::cout << "Enter a number: ";
```