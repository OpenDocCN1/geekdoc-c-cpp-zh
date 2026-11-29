The value of `pc` would then be incremented so that it would move through each character in the string (and so on for each other string in the **words** array):

```
while (*pc != 0) {
 printf("%c ", *pc);
 pc += 1;
}
```

The code dereferences the pointer in order to print the current character. It does that by placing an asterisk (the **indirection** operator) before it (*pc).

# ## Indirection and Command-line Arguments

Here's another very common example of multiple indirection. This program displays any arguments passed to it on the command line, one argument per line.

```
// CommandLineArgs
int main(int argc, char **argv) {
 int i;

 for (int i = 0; i < argc; i++) {
 printf("arg %d is %s\n", i, argv[i]);
 }

 printf("\n\n");

 for (i = 0; i < argc; i++) {
 printf("arg %d is %s\n", i, *argv);
 argv += 1;
 }
 return 0;
}
```

You will often find that the `main()` function of a C program declares the argument `argv` preceded by two stars:

```
int main(int argc, char **argv)
```

As you know that means `argv` is a pointer to a pointer to, in this case, a `char`. It is initialized with any arguments passed at the command line. The `argc` argument is an **integer** which supplies the number or 'count' of arguments.

If you want to access the arguments you can simply treat `argv` as an array and print out the strings in a simple for loop as I have done here: