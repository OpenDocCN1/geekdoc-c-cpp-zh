+   6. Experiment, in the Command Window, with using the **fprintf** function for real numbers. Make a note of what happens for each. Use **fprintf** to print the real number 12345.6789
+   - without specifying any field width
+   - in a field width of 10 with four decimal places
+   - in a field width of 10 with two decimal places
+   - in a field width of 6 with four decimal places
+   - in a field width of 2 with four decimal places

+   7. Experiment in the Command Window with using the **fprintf** function for integers. Make a note of what happens for each. Use **fprintf** to print the integer 12345
+   - without specifying any field width
+   - in a field width of 5
+   - in a field width of 8
+   - in a field width of 3

8. Create the following variables:

```
x = 12.34;
y = 4.56;
```

Then, fill in the **fprintf** statements using these variables that will accomplish the following:

```
>> fprintf(
x is 12.340
>> fprintf(
x is 12
>> fprintf(
y is 4.6
>> fprintf(
y is 4.6 !
```

9. Write a script to prompt the user for the length and width of a rectangle, and print its area with two decimal places. Put comments in the script.

10. Write a script called echoname that will prompt the user for his or her name, and then echo the name in a sentence in the following format (use %s to print it):

```
>> echoname
What is your name? Susan
Wow, your name is Susan!
```

11. Write a script called echostring that will prompt the user for a string, and will echo print the string in quotes:

```
>> echostring
Enter your string: hi there
Your string was: 'hi there'
```

12. In the metric system, fluid flow is measured in cubic meters per second (m^3/s). A cubic foot per second (ft^3/s) is equivalent to 0.028 m^3/s. Write a script titled flowrate that will prompt the user for flow in cubic meters per second and will