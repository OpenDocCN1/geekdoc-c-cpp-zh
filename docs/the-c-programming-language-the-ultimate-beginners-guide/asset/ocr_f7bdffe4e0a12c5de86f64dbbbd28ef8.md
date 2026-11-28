to a `c`' from an `f`', to read in a single character value. Don't forget to change the prompt and placeholder at line 9.

With the variable `x` being a character variable, you need the `%c` placeholders to read in the proper values.

```
1 #include <stdio.h>
2 
3 int main()
4 {
5 char x;
6 
7 printf("Type a character: ");
8 scanf("%c", &x);
9 printf("Character %c\n", x);
10 
11 return(0);
12 }
13
```

Save the changes, and then build and run the code. You could also use the `scanf()` function to read in strings, but you'll find peculiarities in this operation. Take a look at the code below:

```
1 #include <stdio.h>
2 
3 int main()
4 {
5 char name[15];
6 
7 printf("Your name? ");
8 scanf("%s", name);
9 printf("You are %s.\n", name);
10 
11 return(0);
12 {
13
```

On line 5, the `name` variable is created. It has room to store 14 characters, plus one additional character for the null at the end of the string. The `scanf()` function at line 8 uses the `%s` placeholder to read in a string. The variable `name` is used without the ampersand. That's because `name` is a character array, and arrays do not require the ampersand operator. Build and run this code.

In the terminal window that appears, type your name and press the Enter key. As you can see, the string is read and displayed.