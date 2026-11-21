
- 12. With a matrix, when would:
  - your outer loop be over the rows
  - your outer loop be over the columns
  - it not matter which is the outer and which is the inner loop?

- 13. Write a script that will print the following multiplication table:

```
1
2   4
3   6   9
4   8  12  16
5  10  15  20  25
```

- 14. Execute this script and be amazed by the results! You can try more points to get a clearer picture, but it may take a while to run.

```
clear
clf
x = rand;
y = rand;
plot(x,y)

hold on
for it = 1:10000
    cochi = round(rand*2);
    if cochi == 0
        x = x/2;
        y = y/2;
    elseif cochi == 1
        x = (x+1)/2;
        y = y/2;
    else
        x = (x+0.5)/2;
        y = (y+1)/2;
    end
    plot(x,y)
end
hold on
end
```

- 15. A machine cuts N pieces of a pipe. After each cut, each piece of pipe is weighed and its length is measured, these two values are then stored in a file called pipe.dat (first the weight and then the length on each line of the file). Ignoring units, the weight is supposed to be between 2.1 and 2.3, inclusive, and the length is supposed to be between 10.3 and 10.4, inclusive. The following is just the beginning of what will be a long script to work with these data. For now, the script will just count how many rejects there are. A reject is any piece of pipe that has an invalid weight and/or length. As a simple example, if N is 3 (meaning three lines in the file) and the file stores:
2.14 10.30
2.32 10.36
2.10 10.35
there is only one reject – the second one, as it weighs too much. The script would print:
There were 1 rejects.

There are many applications of signal processing. Voltages, currents, and sounds are all examples of signals that are studied in a diverse range of disciplines, such as biomedical engineering, acoustics, and telecommunications. Sampling discrete data points from a continuous signal is an important concept.

- 16. A sound engineer has recorded a sound signal from a microphone. The sound signal was “sampled”, meaning that values at discrete intervals were recorded (rather than a continuous sound signal). The units of each data sample are volts. The microphone was not on at all times, however, so the data samples that are below a certain threshold are considered to be data values that were samples when the microphone was not on and therefore not valid data samples. The sound engineer would like to know the average voltage of the sound signal. Write a script that will ask the user for the threshold and the number of data samples, and then for the individual data samples. The program will then print the average and a count of the VALID data samples, or an error message if there were no valid data samples. An example of what the input and output would look like in the Command Window is shown as follows.

```
Please enter the threshold below which samples will be considered to be invalid: 3.0
Please enter the number of data samples to enter: 6
Please enter a data sample: 0.4
Please enter a data sample: 5.5
Please enter a data sample: 5.0
Please enter a data sample: 6.2
Please enter a data sample: 0.3
Please enter a data sample: 5.4
The average of the 4 valid data samples is 5.53 volts.
```

> Note
> In the absence of valid data samples, the program would print an error message instead of the last line shown.

- 17. Trace this to figure out what the result will be and then type it into MATLAB to verify the results.

```
count = 0;
number = 8;
while number > 3
    number = number - 2;
    fprintf('number is %d\n', number)
    count = count + 1;
end
fprintf('count is %d\n', count)
```

- 18. Trace this to figure out what the result will be and then type it into MATLAB to verify the results:

```
count = 0;
number = 8;
while number > 3
    fprintf('number is %d\n', number)
    number = number - 2;
    count = count + 1;
end
fprintf('count is %d\n', count)
```

- 19. The inverse of the mathematical constant e can be approximated as follows:

\(\frac{1}{e} = (1 - \frac{1}{n})^n\)

Write a script that will loop through values of n until the difference between the approximation and the actual value is less than 0.0001. The script should then print out the built-in value of e^1 and the approximation to four decimal places, and also print the value of n required for such accuracy.

- 20. Write a script (e.g., called findmine) that will prompt the user for minimum and maximum integers, and then another integer which is the user’s choice in the range from the minimum to the maximum. The script will then generate random integers in the range from the minimum to the maximum until a match for the user’s choice is generated. The script will print how many random integers had to be generated until a match for the user’s choice was found. For example, running this script might result in this output:

```
>> findmine
Please enter your minimum value: -2
Please enter your maximum value: 3
Now enter your choice in this range: 0
It took 3 tries to generate your number
```

- 21. Write a script echoleters that will prompt the user for letters of the alphabet and echo print them until the user enters a character that is not a letter of the alphabet. At that point, the script will print the nonletter and a count of how many letters were entered. Here are examples of running this script:

```
>> echoleters
Enter a letter: T
Thanks, you entered a T
Enter a letter: a
Thanks, you entered a a
Enter a letter: 8
8 is not a letter
You entered 2 letters
>> echoleters
Enter a letter: !
! is not a letter
You entered 0 letters
```

- 22. A blizzard is a massive snowstorm. Definitions vary, but, for our purposes, we will assume that a blizzard is characterized by both winds of 30 mph or higher and blowing snow that leads to visibility of 0.5 miles or less, sustained for at least 4 hours. Data from a storm one day has been stored in a file `stormtrack.dat`. There are 24 lines in the file — one for each hour of the day. Each line in the file has the wind speed and visibility at a location. Create a sample data file. Read this data from the file and determine whether blizzard conditions were met during this day or not.

- 23. Given the following loop:

```
while x < 10
    action
end
```

  - For what values of the variable x would the action of the loop be skipped entirely?
  - If the variable x is initialized to have the value of 5 before the loop, what would the action have to include in order for this to not be an infinite loop?

- 24. In thermodynamics, the Carnot efficiency is the maximum possible efficiency of a heat engine operating between two reservoirs at different temperatures. The Carnot efficiency is given as

\(\eta = 1 - \frac{T_C}{T_H}\)

where \(T_C\) and \(T_H\) are the absolute temperatures at the cold and hot reservoirs, respectively. Write a script that will prompt the user for the two reservoir temperatures in Kelvin and print the corresponding Carnot efficiency to three decimal places. The script should error-check the user's input as absolute temperature cannot be \(\le 0\). The script should also swap the temperature values if \(T_H\) is less than \(T_C\).

- 25. Write a script that will use the **menu** function to present the user with choices for functions “fix”, “floor”, and “ceil”. Error-check by looping to display the menu until the user pushes one of the buttons (an error could occur if the user clicks on the “X” on the menu box, rather than pushing one of the buttons). Then, generate a random number box and print the result of the user’s function choice of that number (e.g. **fix(5)**).

- 26. Write a script called *pretemps* that will prompt the user for a maximum Celsius value in the range from –16 to 20; error-check to make sure it’s in that range. Then, print a table showing degrees Fahrenheit and degrees Celsius until this maximum is reached. The first value that exceeds the maximum should not be printed. The table should start at 0 degrees Fahrenheit and increment by 5 degrees Fahrenheit until the max (in Celsius) is reached. Both temperatures should be printed with a field width of 6 and one decimal place. The formula is C = 5/9 (F–32).

- 27. Write a **for** loop that will print the elements from a vector variable in sentence format, regardless of the length of the vector. For example, if this is the vector: >> vec = [5.5 11 3.45]; this would be the result:

```
Element 1 is 5.50.
Element 2 is 11.00.
Element 3 is 3.45.
```

- 28. Write a function that will receive a matrix as an input argument, and will calculate and return the overall average of all numbers in the matrix. Use loops, not built-in functions, to calculate the average.

- 29. Create a 3 x 5 matrix. Perform each of the following using loops (with **if** statements if necessary):
  - find the maximum value in each column
  - find the maximum value in each row
  - find the maximum value in the entire matrix.

- 30. Create a vector of 5 random integers, each in the inclusive range from –10 to 10. Perform each of the following using loops (with **if** statements if necessary):
  - subtract 3 from each element
  - count how many are positive
  - get the absolute value of each element
  - find the maximum.

- 31. The following code was written by somebody who does not know how to use MATLAB efficiently. Rewrite this as a single statement that will accomplish exactly the same thing for a matrix variable *mat* (e.g., vectorize this code):
