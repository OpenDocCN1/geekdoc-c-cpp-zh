```
Horse
You entered Horse
Enter the name of an animal.
Enter Quit to stop.
Bovine
You entered Bovine
Enter the name of an animal.
Enter Quit to stop.
Sheep
You entered Sheep
Enter the name of an animal.
Enter Quit to stop.
Quit
```

You might ask, Why not just use a pair of letters or an integer number as a code to represent each animal in a program? The answer is that we use enumeration types to make our programs more readable; they are another way to make the code more self-documenting.

# Returning a Function Value

So far, we have been using value-returning functions to compute and return values of built-in types such as int, float, and char:

```
int Factorial( int );
float CargoMoment( int );
```

C++ allows a function return value to be of any data type—built-in or user defined—except an array (a data type we examine in later chapters, and for which there are special rules regarding return from a function).

In the last section, we wrote a Switch statement to convert an input string into a value of type Animals. Now let’s write a value-returning function that performs this task. Notice how the function heading declares the data type of the return value to be Animals:

```
Animals StrToAnimal(string str)
{
    switch (toupper(str.at(0)))
    {
        case 'R' : if (toupper(str.at(1)) == 'O')
                    return RODENT;
                 else
                    return REPTILE;
        case 'C' : return CAT;
        case 'D' : return DOG;
        case 'B' : if (toupper(str.at(1)) == 'I')
                    return BIRD;
                 else
                    return BOVINE;
        case 'H' : return HORSE;
        default : return SHEEP;
    }
}
```