
creates x and y vectors for the data points. After the loop, it plots these points and attempts to close the file. The script should print whether the file was successfully closed.

- 2. Modify the script from the previous problem. Assume that the data file is in exactly that format, but do not assume that the number of lines in the file is known. Instead of using a for loop, loop until the end of the file is reached. The number of points, however, should be in the plot title.

Medical organizations store a lot of very personal information on their patients. There is an acute need for improved methods of storing, sharing, and encrypting these medical records. Being able to read from and write to the data files is just the first step.

- 3. For a biomedical experiment, the names and weights of some patients have been stored in a file named patdatwts.dat. For example, the file might look like this:

```
Darby George 166.2
Helen Dee 143.5
Giovanni Lupa 192.4
Cat Donovan 215.1
```

Create this data file first. Then, write a script readpatwts that will first attempt to open the file. If the file open is not successful, an error message should be printed. If it is successful, the script will read the data into strings, one line at a time. Print for each person the name in the form 'last,first' followed by the weight. Also, calculate and print the average weight. Finally, print whether the file close was successful. For example, the result of running the script would look like this:

```
>> readpatwts
George, Darby 166.2
Dee, Helen 143.5
Lupa, Giovanni 192.4
Donovan, Cat 215.1
The ave weight is 179.30
File close successful
```

- 4. Create a data file to store blood donor information for a biomedical research company. For every donor, store the person's name, blood type, Rh factor, and blood pressure information. The blood type is A, B, AB, or O. The Rh factor is + or -. The blood pressure consists of two readings: systolic and diastolic (both are double numbers). Write a script to read from your file into a data structure and print the information from the file.

- 5. Create a file called parts_inv.dat that stores on each line a part number, cost, and quantity in inventory, in the following format:

```
123 5.99 52
456 3.97 100
333 2.22 567
```

Use `fscanf` to read this information, and print the total dollar amount of inventory (the sum of the cost multiplied by the quantity for each part).

- 6. A data file called `mathfile.dat` stores three characters on each line: an operand (a single-digit number), an operator (a one-character operator, such as +, -, /, *, ^), and then another operand (a single-digit number). For example, it might look like this:

```
>> type mathfile.dat
5+2
4-3
8/1
3+3
```

You are to write a script that will use `fgetl` to read from the file, one line at a time, perform the specified operation, and print the result.

- 7. Create a file that stores on each line a letter, a space, and a real number. For example, it might look like this:

```
e 5.4
f 3.3
c 2.2
f 1.1
c 2.2
```

Write a script that uses `textscan` to read from this file. It will print the sum of the numbers in the file. The script should error-check the file open and close, and print error messages as necessary.

- 8. Create a file named `phonenos.dat` that contains phone numbers in the following form:

```
6012425932
6178987654
8034562468
```

Read the phone numbers from the file and print them in the following form:

```
601-242-5932
```

Use `load` to read the phone numbers.

- 9. Create the file `phonenos.dat` as in Exercise 8. Use `textscan` to read the phone numbers, and then print them in the previous format.

- 10. Create the file `phonenos.dat` as in Exercise 8. Use `fgetl` to read the phone numbers in a loop, and then print them in the previous format.

- 11. Modify any of the previous scripts to write the phone numbers in the new format to a new file.

- 12. Write a script that will prompt the user for the name of a file from which to read. Loop to error-check until the user enters a valid filename that can be opened. (Note: This would be part of a longer program that would actually do something with the file, but for this problem all you have to do is error-check until the user enters a valid filename that can be read.)

- 13. Write a script to read in division codes and sales for a company from a file that has the following format:

```
A 4.2
B 3.9
```

Print the division with the highest sales.

- 14. Assume that a file named testread.dat stores the following:

```
110x0.123y5.67z8.45
120x0.543y6.77z11.56
```

Assume that the following are typed sequentially. What would the values be?

```
fid = fopen('testread.dat')
fileline = fgetl(fid)
[beg endline] = strtok(fileline,'y')
length(beg)
feof(fid)
```

- 15. Create a data file to store information on hurricanes. Each line in the file should have the name of the hurricane, its speed in miles per hour, and the diameter of its eye in miles. Then, write a script to read this information from the file and create a vector of structures to store it. Print the name and area of the eye for each hurricane.

- 16. Write a script that will loop to prompt the user for n circle radii. The script will call a function to calculate the area of each circle, and will write the results in sentence form to a file.

- 17. The wind chill factor (WCF) measures how cold it feels with a given air temperature (T, in degrees Fahrenheit) and wind speed (V, in miles per hour). One formula for the WCF follows:

```
WCF = 35.7 + 0.6 T - 35.7 (V^0.16) + 0.43 T (V^0.16)
```

Create a table showing WCFs for temperatures ranging from -20 to 55 in steps of 5, and wind speeds ranging from 0 to 55 in steps of 5. Write this to a file named wcftable.dat.

- 18. Create a data file that has points in a three-dimensional space stored in the following format:

```
x 2.2 y 5.3 z 1.8
```

Do this by creating x, y, and z vectors and then use fprintf to create the file in the specified format.

- 19. Create a file that contains college department names and enrollments. For example, it might look like this:

```
Aerospace 201
Civil 45
Mechanical 66
```

Write a script that will read the information from this file and create a new file that has just the first four characters from the department names, followed by the enrollments.
The new file will be in this form:

```
Aero 201
Civl 45
Mech 66
```

- 20. A software package writes data to a file in a format that includes curly braces around each line and commas separating the values. For example, a data file mm.dat might look like this:

```
{33, 2, 11}
{45, 9, 3}
```

Use the fgetl function in a loop to read these data in. Create a matrix that stores just the numbers, and write the matrix to a new file. Assume that each line in the original file contains the same number of numbers.

- 21. A file stores sales data (in millions) by quarter. For example, the format may look like this:

```
2007Q1 4.5
2007Q2 5.2
```

Create the described file and then append the next quarter's data to it.

- 22. Create a spreadsheet that has on each line an integer student identification number followed by three quiz grades for that student. Read that information from the spreadsheet into a matrix, and print the average quiz score for each student.

- 23. The xlswrite function can write the contents of a cell array to a spreadsheet. A manufacturer stores information on the weights of selected parts in a cell array. Each row stores the part identifier code followed by weights of certain sample parts. To simulate this, create the following cell array.

```
>> parts = {'A221', 4.41 4.44 4.39 4.39
          '229', 8.88 8.95 8.84 8.92}
```

Then, write the cell array to a spreadsheet file.

- 24. A spreadsheet popdata.xls stores the population every 20 years for a small town that underwent a boom and then decline. Create this spreadsheet (include the header
