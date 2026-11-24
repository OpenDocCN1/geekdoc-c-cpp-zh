outPort. If you want to write two characters to the port, for example an O followed by an N, you might have the following code:

```
*outPort = 'O';
*outPort = 'N';
```

A smart compiler might notice two successive assignments to the same location and, because outPort isn't being modified in between, simply remove the first assignment from the program. To prevent this from happening, you declare outPort to be a volatile pointer, as follows:

```
volatile char *outPort;
```

# The restrict Qualifier

Like the register qualifier, restrict is an optimization hint for the compiler. As such, the compiler can choose to ignore it. It is used to tell the compiler that a particular pointer is the only reference (either indirect or direct) to the value it points to throughout its scope. That is, the same value is not referenced by any other pointer or variable within that scope.

The lines

```
int * restrict intPtrA;
int * restrict intPtrB;
```

tell the compiler that, for the duration of the scope in which intPtrA and intPtrB are defined, they will never access the same value. Their use for pointing to integers inside an array, for example, is mutually exclusive.

# Command-line Arguments

Many times, a program is developed that requires the user to enter a small amount of information at the terminal. This information might consist of a number indicating the triangular number that you want to have calculated or a word that you want to have looked up in a dictionary.

Rather than having the program request this type of information from the user, you can supply the information to the program at the time the program is executed. This capability is provided by what is known as command-line arguments.

As pointed out previously, the only distinguishing quality of the function main() is that its name is special; it specifies where program execution is to begin. In fact, the function main() is actually called upon at the start of program execution by the C system (known more formally as the runtime system), just as you call a function from within your own C program. When main() completes execution, control is returned to the runtime system, which then knows that your program has completed execution.