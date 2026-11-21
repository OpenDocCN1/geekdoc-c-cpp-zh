
The reason that i is initialized to 0 rather than 1 is that the first time the loop action is executed, i becomes 1 and fac becomes 1 so that we have 1 and 1!, which is 1.

### 4.3.1 Multiple conditions in a while loop

In the facthigh function, the condition in the while loop consisted of one expression, which tested whether or not the variable fac was less than or equal to the variable high. In many cases, however, the condition will be more complicated than that and could use either the or operator || or the and operator &&. For example, it may be that it is desired to stay in a while loop as long as a variable x is in a particular range:

```
while x >= 0 && x <= 100
```

As another example, continuing the action of a loop may be desired as long as at least one of two variables is in a specified range:

```
while x < 50 || y < 100
```

### 4.3.2 Reading from a file in a while loop

The following example illustrates reading from a data file using a while loop. Data from an experiment has been recorded in a file called expdat.dat. The file has some numbers followed by a -99, then more numbers, all on the same line. The only data values that we are interested in, however, are those before -99.

The algorithm for the script will be:

- 1. Read the data from the file into a vector.
- 2. Create a new vector variable newvec that only has the data values up to but not including the -99.
- 3. Plot the new vector values, using black circles.

For example, if the file contains the following:

```
3.1 11 5.2 8.9 -99 4.4 62
```

the plot produced would look like Figure 4.1.

For simplicity, we will assume that the file format is as specified. Using load will create a vector with the name expdat, which contains the values from the file. Also, since this is generic data we will omit the plot labels for simplicity.

![](img/ba0edf71dd2fc2d81a95c4b6a9b8f092_151_0.png)

FIGURE 4.1 Plot of some (but not all) data from a file

### THE PROGRAMMING CONCEPT

Using the programming method, we would loop through the vector until the -99 is found, creating a new vector by storing each element from expdir in the vector newvec.

```
findvalwhile.m
% Reads data from a file, but only plots the numbers
% up to a flag of -99. Uses a while loop.

load expdat.dat

i = 1;
while expdir(i) ~= -99
   newvec(i) = expdir(i);
   i = i + 1;
end

plot (newvec, 'ko')
title('Valid data')
```

### THE EFFICIENT METHOD

A more efficient method using built-in functions will be shown in the next chapter.

### 4.3.3 Input in a while loop

Sometimes a while loop is used to process input from the user as long as the user is entering data in a correct format. The following script repeats the process of prompting the user, reading in a positive number, and echo printing it, as long as the user correctly enters positive numbers when prompted. As soon as the user types in a negative number, the program will print “OK” and end.

```
whileposnum.m
% Prompts the user and echo prints the numbers entered
% until the user enters a negative number

inputnum=input('Enter a positive number: ');
while inputnum >= 0
   fprintf('You entered a %d.\n\n',inputnum)
   inputnum = input('Enter a positive number: ');
end
fprintf('OK!\n')
```

When the script is executed, the input/output might look like this:

```
>> whileposnum
Enter a positive number: 6
You entered a 6.

Enter a positive number: -2
OK!
```

Note that the prompt is repeated in the script: once before the loop, and then again at the end of the action. This is done so that every time the condition is evaluated, there is a new value of `inputnum` to check. If the user enters a negative number the first time, no values would be echo printed:

```
>> whileposnum
Enter a positive number: -33
OK!
```

As we have seen previously, MATLAB will give an error message if a character is entered rather than a number.

```
>> whileposnum
Enter a positive number: a
??? Error using ==> input
Undefined function or variable 'a'.

Enter a positive number: -4
OK!
```

However, if the character is actually the name of a variable, it will use the value of that variable as the input. For example:

```
>> a=5;
>> whileposnum
Enter a positive number: a
You entered a 5.

Enter a positive number: -4
OK!
```

### 4.3.4 Counting in a while loop

Although while loops are used when the number of times the action will be repeated is not known ahead of time, it is frequently useful to know how many times the action was in fact repeated. In that case, it is necessary to *count* the number of times that the action is executed. The following variation on the previous script counts the number of positive numbers that the user successfully enters.

> **Note**
> This example illustrates a very important feature of `while` loops: It is possible that the action will not be executed at all, if the value of the condition is false the first time it is evaluated.

```
countposnum.m
% Prompts the user for positive numbers and echo prints as
% long as the user enters positive numbers
% Counts the positive numbers entered by the user
counter=0;
inputnum=input('Enter a positive number: ');
while inputnum > 0
    fprintf('You entered a %d.\n\n',inputnum)
    counter = counter + 1;
    inputnum = input('Enter a positive number: ');
end
fprintf('Thanks, you entered %d positive numbers.\n',counter)
```

The script initializes a variable counter to 0. Then, in the while loop action, every time the user successfully enters a number, the script increments the counter variable. At the end of the script, it prints the number of positive numbers that were entered.

```
>> countposnum
Enter a positive number: 4
You entered a 4.
Enter a positive number: 8
You entered a 8.
Enter a positive number: 11
You entered a 11.
Enter a positive number: -4
Thanks, you entered 3 positive numbers.
```

### PRACTICE 4.8

Write a script aveposnum that will repeat the process of prompting the user for positive numbers, until the user enters a negative number, as just shown. Instead of echo printing them, however, the script will print the average (just the positive numbers). If no positive numbers are entered, the script will print an error message instead of the average. Examples of executing this script follow.

```
>> aveposnum
Enter a positive number: -5
No positive numbers to average.
>> aveposnum
Enter a positive number: 8
Enter a positive number: 3
Enter a positive number: 4
Enter a positive number: -6
The average was 5.00.
```

### 4.3.5 Error-checking user input in a while loop

In most applications, when the user is prompted to enter something, there is a valid range of values. If the user enters an incorrect value, rather than having the program carry on with an incorrect value, or just printing an error message, the program should repeat the prompt. The program should keep prompting the user, reading the value, and checking it, until the user enters a value that is in the correct range. This is a very common application of a conditional loop: looping until the user correctly enters a value in a program. This is called error-checking.

For example, the following script prompts the user to enter a positive number, and loops to print an error message and repeat the prompt until the user finally enters a positive number.

```
readonenum.m
% Loop until the user enters a positive number
inputnum=input('Enter a positive number: ');
while inputnum < 0
    inputnum = input('Invalid! Enter a positive number: ');
end
fprintf('Thanks, you entered a %f.\n',inputnum)
```

An example of running this script follows:

```
>> readonenum
Enter a positive number: -5
Invalid! Enter a positive number: -2.2
Invalid! Enter a positive number: c
??? Error using ==> input
Undefined function or variable 'c'.

Invalid! Enter a positive number: 44
Thanks, you entered a 44.0
```

> **Note** MATLAB itself catches the character input and prints an error message and repeats the prompt when the c was entered.

## QUICK QUESTION!

How could we vary the previous example, so that the script asks the user to enter positive numbers n times, where n is an integer defined to be 37?
Answer: Every time that the user enters a value, the script checks and in a while loop keeps telling the user that it's input until a valid positive number is entered. By putting the error-check in a for loop that repeats n times, the user is forced eventually to enter three positive numbers, as shown in the following
