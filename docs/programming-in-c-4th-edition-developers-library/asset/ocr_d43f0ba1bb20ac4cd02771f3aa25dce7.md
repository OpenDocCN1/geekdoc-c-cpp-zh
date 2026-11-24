```
nread);
fprintf (stderr, "i = %i, j = %i, k = %i\n", i, j, k);
#endif
printf ("%i\n", process (i, j, k));
return 0;
}
```

# Program 17.1 Output

```
1 2 3
Number of integers read = 3
i = 1, j = 2, k = 3
6
```

# Program 17.1 Output (Rerun)

```
1 2 e
Number of integers read = 2
i = 1, j = 2, k = 0
3
```

Note that the value displayed for k can be anything because its value was not set by the scanf () call and it was not initialized by the program.

The statements

Click here to view code image

```
#ifdef DEBUG
fprintf (stderr, "Number of integers read = %i\n",
nread);
fprintf (stderr, "i = %d, j = %d, k = %d\n", i, j,
k);
#endif
```

are analyzed by the preprocessor. If the identifier DEBUG has been previously defined (#ifdef DEBUG), the preprocessor sends the statements that follow up to the #endif (the two fprintf () calls) to the compiler to be compiled. If DEBUG hasn't been defined, the two fprintf () calls never make it to the compiler (they're removed from the program by the preprocessor). As you can see, the program prints out messages after it reads in the integers. The second time the program is run, an invalid character is entered (e). The debugging output informs you of the error. Note that to turn off the debugging code, all you have to do is remove (or comment out) the line

```
#define DEBUG
```