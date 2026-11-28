
The type of data held by the variable is also unimportant. In a shell program, there is only one type of variable, and no distinction is made between text and numeric data, or between different types of numeric data. All variables are stored as strings. Numeric operations can be performed upon variables, but the variables are passed to the appropriate operator as strings and then converted before the numeric operation is performed. If a numeric result is stored in a variable, it is automatically converted back to a string before storage. This is another shortcut provided by shell programming. The idea is to relieve any burden upon the programmer with regards to explicit data typing.

By convention, variables are often named using all uppercase letters. This allows them to be seen more easily and differentiated from other code. If a variable is named using two or more words, then by convention the underscore character is often used to separate the words. For example:

```
#!/bin/sh
AUTHOR_NAME="Douglas Adams"
```

Some variables are declared automatically. For example:

```
#!/bin/sh
echo Run with $# arguments
echo First three command line arguments:
echo $0
echo $1
echo $2
echo PID is $$
```

If this code is stored in a file named vars.sh, then executing it produces output like the following:

```
ahoover@video> vars.sh turtle frog tree
Run with 3 arguments
First three command line arguments:
vars.sh
turtle
frog
PID is 23061
ahoover@video>
```

The command line arguments are stored similarly to how they are stored for a C program. The process ID can be useful if multiple copies of the script are executed concurrently. Each process can use its PID to uniquely name temporary storage files or other constructs that would otherwise collide.

Most scripts do not use a large number of variables. The idea behind all these shortcuts and conventions in shell programming is to save time while writing a program. Most scripting languages remove or limit the need for variable declaration, type casting, and data conversion. Some scripting languages go so far as to eliminate the need for naming variables at all. This will be seen in some examples for the Perl scripting language.

### 9.2.3 Loops

There are two simple loops in Bourne shell programming: `for` and `while`. The for statement iterates a variable through a list of values, executing one iteration per value. For example:

```
#!/bin/sh
for i in 1 2 5 tree frog
do
    echo "file${i}.txt"
done
```

If this code is stored in a file named loop1.sh, then executing it produces the following output:

```
ahoover@video> loop1.sh
file1.txt
file2.txt
file5.txt
filetree.txt
filefrog.txt
ahoover@video>
```

The for statement provides a convenient shortcut method for creating a list of strings that differ only in part, as shown in this example. This is often useful for creating, moving, or renaming a large number of files.

The while statement executes a loop until a test condition has been satisfied. For example:

```
#!/bin/sh
NAME=Unknown
while [ "$NAME" != "Fred" ]
do
    echo Who are you?
    read NAME
    echo Let me see ...
done
echo Found you!
```

If this code is stored in a file named loop2.sh, then executing it produces output like the following:

```
ahoover@video> loop2.sh
Who are you?
Joe
Let me see ...
Who are you?
Fred
Let me see ...
Found you!
ahoover@video>
```

The while statement is used in shell scripting as it is used in many languages, namely, for the processing of data of unknown length.

### 9.2.4 Conditionals

The if statement is the primary method of program flow control in shell scripting. For example:

```
#!/bin/sh
NAME="Fred"
if [ "$NAME" = "Fred" ]; then
    echo Matches
fi
```

If this code is stored in a file named if1.sh, then executing it produces the following output:

```
ahoover@video> if1.sh
Matches
ahoover@video>
```

The if statement tests a condition; if the condition is true, then the code inside the delimiters then and fi is executed.

The if statement can contain else clauses, similar to most programming languages. For example:

```
#!/bin/sh
NAME="Joe"
if [ $NAME = "Fred" ]; then
echo Matches
else
echo No match
fi
```

If this code is stored in a file named if2.sh, then executing it produces the following output:

```
ahoover@video> if2.sh
No match
ahoover@video>
```

Multiple if statements can be chained using the elif statement, similar to other programming languages.

The if statement, and the while statement from the previous section, most commonly use the test program to evaluate a condition. The test program can be called by its full name, “test,” or by a convenient shorthand alias using square brackets. For example:

```
#!/bin/sh
NAME="Joe"
if test $NAME = "Fred" ; then      # one test syntax
echo Hello Fred
fi
if [ $NAME = "Joe" ]; then         # another test syntax
echo Hello Joe
fi
```

If this code is stored in a file named if3.sh, then executing it produces the following output:

```
ahoover@video> if3.sh
Hello Joe
ahoover@video>
```

Each of the two syntaxes is equivalent,4 but the square brackets syntax is usually preferred because it is shorter and somewhat easier to read. Note that when the square bracket syntax is used, all arguments within the square brackets must have preceding and succeeding spaces. These spaces can look redundant when compared to other programming languages, but in shell scripting they are necessary in order to separate all the arguments correctly.

4. The interested reader is encouraged to type which [ at the shell prompt to see the relation between the two syntaxes.

The test program provides a shorthand method for evaluating simple string equivalencies, as shown in the previous examples. Strings can also be tested for nonequality and other conditions. For example:

```
#!/bin/sh
NAME="Fred"
GHOST=""

if [ "$NAME" != "Joe" ]; then
    echo Where\'s Joe?
fi

if [ -z "$GHOST" ]; then
    echo Boo!
fi

if [ -n "$GHOST" ]; then
    echo I'm not a ghost.
fi
```

If this code is stored in a file named if4.sh, then executing it produces the following output:

```
ahoover@video> if4.sh
Where's Joe?
Boo!
ahoover@video>
```

The -z option tests if a string is empty, while the -n option tests if a string is not empty. Note that in this example all the variables are placed within double quotes. This is a good practice, because if a variable is an empty string, then it will not appear as an argument to the test program and the result will likely differ from what was expected.

Numeric comparisons can be performed with the test program. For example:

```
#!/bin/sh
i=7
j=9

if [ "$i" -lt "$j" ]; then
    echo Lesser
fi

if [ "$i" -gt "$j" ]; then
    echo Greater
fi
```

If this code is stored in a file named if5.sh, then executing it produces the following output:

```
ahoover@video> if5.sh
Lesser
ahoover@video>
```

The flag -lt tests if the first argument is less than the second; the flag -gt tests if the first argument is greater than the second. The flags -le and -ge also test for equality but include the case where the arguments are equal in the evaluation.

File properties can be evaluated using the test program. For example:

```
#!/bin/sh
FILE=if6.sh
if [ -f "$FILE" ]; then
    echo FILE exists
fi
if [ -x "$FILE" ]; then
    echo FILE is executable
fi
```

If this code is stored in a file named if6.sh, then executing it produces the following output:

```
ahoover@video> if6.sh
FILE exists
FILE is executable
ahoover@video>
```

The flag -f tests whether or not a file with the given name exists. The flags -r, -w, and -x test whether or not the read, write, and execute permissions for the file are set. The flag -d tests if the given filename is a directory. Other flags test additional properties of files.

Together, the if statement and test program give a convenient shorthand method for control flow. For example, these methods would be suitable to write a program that searches a set of text files in some nontrivial manner. Compared to writing the same program in C, using these methods in a shell script would likely save programming time.

### 9.2.5 Shell External Programs

The Bourne shell interpreter has only a few built-in commands and language constructs. In order to write shell scripts, a programmer typically takes advantage
