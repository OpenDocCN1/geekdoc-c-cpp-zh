Here is a sample run of the program. The data entered by the user are highlighted, and are followed by the output.

```
Test run
23 6 33.40
Test run
23 6 33.4 200.4
```

+   - 4.1.1 Write an input statement that reads three integer values into variables a, b, and c. (pp. 143–146)
+   - 4.1.2 If an input line contains Jones, Walker Thomas what will be the values in the string variables first, middle, and last when the following statement is executed? (pp. 151–153) `cin >> first >> middle >> last;`
+   - 4.1.3 What do we call the process of placing values from an outside data set into variables in a program? (p. 140)
+   - 4.1.4 Which operator do you use for program input, >> or <<? (p. 143)
+   - 4.1.5 Why can an input statement specify only variables as its operands? (p. 145)
+   - 4.1.6 What is a reading marker used for? (p. 146)
+   - 4.1.7 The << operator skips spaces when reading input from the console. What function can we use to read characters into a char variable ch and not skip spaces? (p. 148)
+   - 4.1.8 Write a C++ statement that invokes a function to skip 10 characters or skip characters until a space is encountered? (p. 150)

# 4.2 Interactive Input/Output

In Chapter 1, we defined an interactive program as one in which the user communicates directly with the computer. Many of the programs that we write are interactive. There is a certain “etiquette” involved in writing interactive programs that has to do with instructions for the user to follow.

To get data into an interactive program, we begin with input prompts—that is, printed messages explaining what the user should enter. Without these messages, the user has no idea which data values to type. In many cases, a program also should print out all of the data values typed in by the user so that the user can verify that they were entered correctly. Printing out the input values is called echo printing.