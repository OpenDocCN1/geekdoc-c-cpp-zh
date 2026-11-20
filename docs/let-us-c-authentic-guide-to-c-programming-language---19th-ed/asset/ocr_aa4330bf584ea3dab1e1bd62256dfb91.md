```
int main()
{
    char ch, str[10] ;
    while ( ( ch = fgetc ( stdin ) ) != -1 )
        fputc ( ch, stdout ) ;
    return 0 ;
}
```

+   (b) State True or False:
+   1. We can send arguments at command-line even if we define main( ) function without parameters.
+   2. To use standard file pointers we don't need to open the file using fopen( ).
+   3. The zeroth element of argv array points to the name of the executable file.

(c) Write a program using command-line arguments to search for a word in a file and replace it with the specified word. The usage of the program is shown below.
C> change <old word> <new word> <filename>

(d) Write a program that can be used at command prompt as a calculating utility. The usage of the program is shown below.
C> calc <switch> <n> <m>
where, n and m are two integer operands and switch is either an arithmetic operator or a comparison operator. If arithmetic operator is supplied, the output should be the result of the operation. If comparison operator is supplied then the output should be True or False.

![](bbox=[0.252, 0.65, 0.41, 0.675])

+   • C>, # are called command prompts in Windows and Linux respectively
+   • Command-line arguments are arguments provided to main( ) from command-line
+   • Command-line args are collected in main( ) in variables argc and argv
+       argc - Count of arguments
+       argv - Vector (array) of arguments