```
7:         std::cin >> number;
8:
9:         std::cout << "\nFirst 10 Multiples of " << number << "\n";
10:
11:        for (int counter = 1; counter <= 10; counter++)
12:        {
13:            std::cout << number * counter << " ";
14:        }
15:
16:        std::cout << "\n";
17:
18:        return 0;
19: }
```

Here's sample output for the user input 11:

```
Enter a number: 11
The First 10 Multiples of 11:
11 22 33 44 55 66 77 88 99 110
```

The for statement on line 11 combines on one line the initialization of the integer variable counter, the test that counter is less than 11, and the action to increment to counter all into one line. The body of the for loop is line 13.

> CAUTION
> A common mistake is using a comma (,) instead of a semicolon (;) to separate the sections of a for statement, which results in a compiler error. Another common mistake is to place a semicolon (;) after the closing parenthesis of the for statement. This makes the loop do nothing but loop. Because there are times it makes sense to do this, the compiler does not report an error.

# Advanced for Loops

A for loop can be powerful and flexible. It is not uncommon to initialize more than one variable, test a compound logical expression, and execute more than one statement.

When the initialization and action sections contain more than one statement, they are separated by commas. Here's an example:

```
for (int x = 0, y = 0; x < 10; x++, y++)
{
    std::cout << x * y << "\n";
}
```

This loop has an initialization section that sets up two integer variables: x and y. Take note of the comma between the two declarations.