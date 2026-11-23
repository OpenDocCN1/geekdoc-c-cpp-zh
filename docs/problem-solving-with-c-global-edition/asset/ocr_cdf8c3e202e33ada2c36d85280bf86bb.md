21. Suppose a function named Function1 has a variable named sam declared within the definition of Function1, and a function named Function2 also has a variable named sam declared within the definition of Function2. Will the program compile (assuming everything else is correct)? If the program will compile, will it run (assuming that everything is else is correct)? If it runs, will it generate an error message when run (assuming everything else is correct)? If it runs and does not produce an error message when run, will it give the correct output (assuming everything else is correct)?

22. The following function is supposed to take as arguments a length expressed in feet and inches and return the total number of inches in that many feet and inches. For example, total_inches(1,2) is supposed to return 14, because 1 foot and 2 inches is the same as 14 inches. Will the following function perform correctly? If not, why not?

```
double total_inches(int feet, int inches)
{
    inches = 12 * feet + inches;
    return inches;
}
```

23. Write a function declaration and function definition for a function called read_filter that has no parameters and that returns a value of type double. The function read_filter prompts the user for a value of type double and reads the value into a local variable. The function returns the value read provided this value is greater than or equal to zero and returns zero if the value read is negative.

# PROGRAMMING EXAMPLE The Factorial Function

Display 4.16 contains the function declaration and definition for a commonly used mathematical function known as the factorial function. In mathematics texts, the factorial function is usually written n! and is defined to be the product of all the integers from 1 to n. In traditional mathematical notation, you can define n! as follows:

```
n! = 1 x 2 x 3 x ... x n
```

In the function definition we perform the multiplication with a while loop. Note that the multiplication is performed in the reverse order to what you might expect. The program multiplies by n, then n - 1, then n - 2, and so forth.