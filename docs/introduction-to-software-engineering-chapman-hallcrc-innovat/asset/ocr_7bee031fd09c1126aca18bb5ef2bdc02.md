# Appendix B:
Command-Line Arguments

THE FUNCTION main() in a C or C++ program can interact with its own environment—the operating system of the computer. The communication between the program and the operating system can go in two directions. If the program has an error such as division by 0, then the program communicates with the operating system and the program is halted. Communication in the other direction is done by means of command-line arguments.

Example B.1 presents an example of a program that has command-line arguments. Notice the form of the arguments to main(). These arguments are character strings that are put into the program by an interface between the command shell, which is part of the operating system, and the running program.

```
Example B.1

#include <stdio.h>

int main(int argc, char *argv[])
{
    int i;
    puts("The arguments to this function are:");
    for (i = 0; i < argc; ++i)
        printf("%s\n",argv[i]);
    printf("\n");
}
```

Type in this program and run it. If your executable program was named a.out (which is the default name for executable files under the UNIX operating system), then your output should be the character string

a.out

on a line by itself. (The corresponding output in computers running under MS/DOS would be the character string