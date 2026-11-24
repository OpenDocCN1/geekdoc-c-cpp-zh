combined the two into a single statement, as below, and the open function raised an exception?

```
try :
    outfile = open(filename, "w")
    Write output:
except IOError :
    Handle exception.
finally :
    outfile.close()
```

You could overcome this problem by moving the call to open outside the try block. What problem do you then have?

+   R7.18 What happens when an exception is raised, the code of a finally clause executes, and that code raises an exception of a different kind than the original one? Which one is caught by a surrounding clause? Write a sample program to try it out.

+   R7.19 Suppose the program in Section 7.6 reads a file containing the following values:
+   1
+   2
+   3
+   4
+   What is the outcome? How could the program be improved to give a more accurate error report?

# PROGRAMMING EXERCISES

+   P7.1 Write a program that carries out the following tasks:
+   Open a file with the name hello.txt.
+   Store the message "Hello, World!" in the file.
+   Close the file.
+   Open the same file again.
+   Read the message into a string variable and print it.

+   P7.2 Write a program that reads a file containing text. Read each line and send it to the output file, preceded by line numbers. If the input file is
+   Mary had a little lamb
+   Whose fleece was white as snow.
+   And everywhere that Mary went,
+   The lamb was sure to go!
+   then the program produces the output file
+   /* 1 \/ Mary had a little lamb
+   /* 2 \/ Whose fleece was white as snow.
+   /* 3 \/ And everywhere that Mary went,
+   /* 4 \/ The lamb was sure to go!
+   Prompt the user for the input and output file names.

![](bbox=[0.691, 0.672, 0.922, 0.82])

+   P7.3 Repeat Exercise P7.2, but allow the user to specify the file name on the command-line. If the user doesn't specify any file name, then prompt the user for the name.

+   P7.4 Write a program that reads a file containing two columns of floating-point numbers. Prompt the user for the file name. Print the average of each column.