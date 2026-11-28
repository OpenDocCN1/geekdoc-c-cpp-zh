For example, consider the program from Section 6.1.1.1. It was stored in two source code files named main.c and sqrt.c. A makefile can be written for that program as follows:

```
sqrt : main.o sqrt.o
        gcc -o sqrt main.o sqrt.o
main.o : main.c
        gcc -c main.c
sqrt.o : sqrt.c
        gcc -c sqrt.c
```

This makefile defines three dependency/command blocks. In the first, the executable file sqrt is defined as depending upon the two object code files main.o and sqrt.o. A command is listed for creating the executable file by linking together the two object code files. The second and third blocks give dependencies for the object code files, as well as commands to compile the source code files into the object code files.

Assuming that neither the object code files nor the executable file exists, then this makefile can be used to build the program as follows:

```
ahoover@video> ls
main.c  Makefile  sqrt.c
ahoover@video> make
gcc -c main.c
gcc -c sqrt.c
gcc -o sqrt main.o sqrt.o
ahoover@video> ls
main.c  main.o  Makefile  sqrt  sqrt.c  sqrt.o
ahoover@video>
```

The make program looks for a file named Makefile (or makefile) in the current directory. It parses that file for dependencies and executes the commands for any dependency that needs updating. Updating is determined by comparing the system's last modified times for the files; if the file on the right-hand side of the dependency has been modified more recently than the file on the left-hand side, then the subsequent commands are executed. Notice that with the makefile, the only command that needs to be typed is "make"; all the others are executed automatically.

1. The make program is commonly installed on systems with gcc or a related compiler. An open source version of make, as well as a full manual, can be obtained at www.gnu.org/software/make/ and is managed by the GNU project.