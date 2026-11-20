```
catch( const char* pEx)
{
    cerr << pEx << endl;
    cerr << "Ending program." << endl;
    return 1;
}
```

# How the Function Functions

In main(), you set up the char array, buffer, to accept an expression up to 80 characters long (including the string termination character). The expression is read within the indefinite for loop using the getline() function. After obtaining the input, spaces are removed from the string by calling eatspaces().

All the other things that main() provides for are also within the loop. It checks for an empty string, which consists of just the null character, '\0', in which case the program ends. It also outputs the value returned by expr() function. The statement that does this is in a try block, because both expr() and the number() function that it calls indirectly can throw an exception when things go wrong. The exception thrown by both functions is of the same type. The catch block will catch exceptions of type const char* so it will catch an exception thrown by either function. When an exception is thrown, the catch block outputs the string that is the exception and ends the program.

After you add all the function definitions to the code and compile and run it, you should get output similar to the following:

```
2 * 35
= 70

2/3 + 3/4 + 4/5 + 5/6 + 6/7
= 3.90714

1 + 2.5 = 2.5*2.5 + 2.5*2.5*2.5
= 25.375
```

You can enter as many calculations as you like, and when you are fed up with it, just press Enter to end the program. If you want to see the error handling in action, just enter an invalid expression.

# Extending the Program

Now that you have got a working calculator, you can start to think about extending it. Wouldn't it be nice to be able to handle parentheses in an expression? It can't be that difficult, can it? Let's give it a try.

Think about the relationship between something in parentheses that might appear in an expression and the kind of expression analysis that you have made so far. Look at an example of the kind of expression you want to handle:

```
2*(3 + 4) / 6 - (5 + 6) / (7 + 8)
```

Notice that an expression between parentheses always forms part of a term in our original parlance. Whatever sort of computation you come up with, this is always true. In fact, if you could substitute