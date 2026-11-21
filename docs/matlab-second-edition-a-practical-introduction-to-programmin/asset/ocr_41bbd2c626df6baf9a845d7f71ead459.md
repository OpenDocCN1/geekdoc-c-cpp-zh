Use fscanf to read this information, and print the total dollar amount of inventory (the sum of the cost multiplied by the quantity for each part).

+   6. A data file called mathfile.dat stores three characters on each line: an operand (a single-digit number), an operator (a one-character operator, such as +, -, /, *, ^), and then another operand (a single-digit number). For example, it might look like this:

```
>> type mathfile.dat
5+2
4-3
8-1
3+3
```

You are to write a script that will fgetl to read from the file, one line at a time, perform the specified operation, and print the result.

+   7. Create a file that stores on each line a letter, a space, and a real number. For example, it might look like this:

```
e 5.4
f 3.3
c 2.2
f 1.1
c 2.2
```

Write a script that uses textscan to read from this file. It will print the sum of the numbers in the file. The script should error-check the file open and close, and print error messages as necessary.

+   8. Create a file named phonenos.dat that contains phone numbers in the following form:

```
6012425932
6178987654
8034562468
```

Read the phone numbers from the file and print them in the following form:

```
601-242-5932
```

Use load to read the phone numbers.

+   9. Use the file phonenos.dat as in Exercise 8. Use textscan to read the phone numbers, and then print them in the previous format.

+   10. Create the file phonenos.dat as in Exercise 8. Use fgetl to read the phone numbers in a loop, and then print them in the previous format.

+   11. Modify any of the previous scripts to write the phone numbers in the new format to a new file.

+   12. Write a script that will prompt the user for the name of a file from which to read. Loop to error-check until the user enters a valid filename that can be opened. (Note: This would be part of a longer program that would actually do something with the file, but for this problem all you have to do is error-check until the user enters a valid filename that can be read.)