has as its value the amount of storage required to store one `data_entry` structure. If `data` is defined as an array of `struct data_entry` elements, the expression

Click here to view code image

```
sizeof (data) / sizeof (struct data_entry)
```

gives the number of elements contained in `data` (`data` must be a previously defined array, not a formal parameter or externally referenced array). The expression

Click here to view code image

```
sizeof (data) / sizeof (data[0])
```

produces the same result.

Use the `sizeof` operator wherever possible, to avoid having to calculate and hard-code sizes into your programs.

# Command-Line Arguments

Often a program is developed that requires the user to enter a small amount of information at the terminal. This information might consist of a number indicating the triangular number you want to have calculated or a word you want to have looked up in a dictionary.

Instead of having the program request this type of information from the user, you can supply the information to the program at the time the program is executed. Command-line arguments provide this capability.

We have pointed out that the only distinguishing quality of the function `main` is that its name is special; it specifies where program execution is to begin. In fact, the runtime system actually calls upon the function `main` at the start of program execution, just as you would call a function from within your own program. When `main` completes execution, control returns to the runtime system, which then knows that your program has completed.

When the runtime system calls `main`, two arguments are passed to the function. The first argument, called `argc` by convention (for argument count), is an integer value that specifies the number of arguments typed on the command line. The second argument to `main` is an array of character pointers, called `argv` by convention (for argument vector). In addition, `argc + 1` character pointers are contained in this array. The first entry in this array is either a pointer to the name of the program that is executing or a pointer to a null string if the program name is not available on your system. Subsequent entries in the array point to the values specified in the same line as the command that initiated execution of the program. The last pointer in the `argv` array, `argv[argc]`, is defined to be null.

To access the command-line arguments, the `main` function must be appropriately declared as taking two arguments. The conventional declaration we have used in all the programs in this book suffices:

Click here to view code image

```
int main (int argc, char * argv[])
{
 ...
}
```

Remember, the declaration of `argv` defines an array that contains elements of type “pointer to char.” As a practical use of command-line arguments, suppose that you had developed a program