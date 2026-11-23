![](bbox=[0.04, 0.15, 0.2, 0.24])

```
cout << "This is the end of the program.\n";
```

(Some systems require that final \n, and your system may be one of these.)

+   6. The purpose of this exercise is to produce a catalog of typical syntax errors and error messages that will be encountered by a beginner and to continue acquainting you with the programming environment. This exercise should leave you with a knowledge of what error to look for when given any of a number of common error messages.

Your instructor may have a program for you to use for this exercise. If not, you should use a program from one of the previous Programming Projects.

Deliberately introduce errors to the program, compile, record the error and the error message, fix the error, compile again (to be sure you have the program corrected), then introduce another error. Keep the catalog of errors and add program errors and messages to it as you continue through this course.

The sequence of suggested errors to introduce is:

+   a. Put an extra space between the < and the iostream file name.
+   b. Omit one of the < or > symbols in the include directive.
+   c. Omit the int from int main().
+   d. Omit or misspell the word main.
+   e. Omit one of the ( ); then omit both the ( ).
+   f. Continue in this fashion, deliberately misspelling identifiers (cout, cin, and so on). Omit one or both of the << in the cout statement; leave off the ending curly brace }.

+   7. Write a program that prints out "C S!" in large block letters inside a border of *s followed by two blank lines then the message Computer Science is Cool Stuff. The output should look as follows:

```
****************************
C C C   S S S   !!
C   C   S   S   !!
C   C   S   S   !!
C C C   S S S S   !!
C   C   S   S   !!
C   C   S   S   !!
C   C   S S S S   00
****************************
```

Computer Science is Cool Stuff!!!