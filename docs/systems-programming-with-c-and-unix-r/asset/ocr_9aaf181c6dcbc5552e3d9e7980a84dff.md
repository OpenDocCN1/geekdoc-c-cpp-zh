shorter string. For example, it can be convenient to read that some operation is being performed on a variable instead of verifying all the details each time:

```
#define KAZAM(x) (((x)*3/4)-2)/5)
```

Using the string KAZAM(x) throughout a program would be easier to read, understand, and debug as compared to typing out the full operation each time.

Second, a program can be written with scalability in mind by using macros. It is much easier to change a constant using a text substitution. For example:

```
#define MAX_LINES 20
```

In a program that is working with data and expects a maximum amount, coding that constant using a macro would allow it to be easily changed to a different value at a later time.

Third, text substitutions can be useful for portability. They help in compiling the same source code for different processors or operating systems. For example, an int is usually 4 bytes, but on some systems it may be 2 or 8 bytes. One can use text substitutions to name a 4-byte entity that is replaced by the appropriate data type depending on which machine the code is compiled for as follows:

```
#define four_bytes int /* use on 32-bit machines */
#define four_bytes long int /* use on 16-bit machines */
#define four_bytes short int /* use on 64-bit machines */
main()
{
    four_bytes x,y,a;
.
.
}
```

In this example, the variables x, y, and a will be 4 bytes (either an int, a long int, or a short int), regardless of the system architecture, so long as the appropriate preprocessor directive is executed before compiling. (Only one of the above directives should be kept as shown; the other two should be commented out or omitted using additional preprocessor directives.)

# 6.2.6 Typedefs

A typedef is a tool in the C language for providing an alias for an existing data type. It provides a new name for a data type that already has a name:

```
typedef SomeExistingType MyNewNameForIt;
```