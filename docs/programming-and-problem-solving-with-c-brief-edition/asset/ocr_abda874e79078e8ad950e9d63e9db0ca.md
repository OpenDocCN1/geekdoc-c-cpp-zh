13. Priming reads aren't necessary when a loop is controlled by a sentinel value. True or false?

14. What are the seven questions that must be answered to design a loop?

15. The following code segment is supposed to output the average of the five numbers on each input line, for all of the lines in the file. Instead, it simply outputs the sum of all of the numbers in the file. What's wrong with the code segment? Change the code so that it works correctly.

```
sum = 0;
while (indata)
{
    count = 1;
    while (count <= 5 && indata)
    {
        cin >> number;
        sum = sum + number;
    }
    cout << sum / count << endl;
}
```

# Programming Warm-Up Exercises

+   1. Write a code segment using a While loop that outputs the numbers from -10 to 10.

+   2. Write a code segment using a While loop that sums the integers, counting up from 1, and stops when the sum is greater than 10,000, printing out the integer that was most recently added to the sum.

+   3. Write a looping code segment that takes as input up to 20 integer scores from file indata, and outputs their average. If the file contains fewer than 20 scores, the segment should still output the correct average. If the file contains more than 20 scores, the additional numbers should be ignored. Be sure to consider what happens if the file is empty.

+   4. Write a code segment that reads lines of text from file chapter6, and outputs the number of lines in the file that contain the string "code segment".

+   5. Write a code segment that reads a string from cin. The string should be one of the following: "yes", "no", "yes", or "no". If it is not, the user should be prompted to input an appropriate response, and the process should repeat. Once a valid response is received, the bool variable yes should be assigned true if the response is "yes" or "yes" and false if the response is "no" or "no".

+   6. Write a code segment that prints the days of a month in calendar format. The day of the week on which the month begins is represented by an int variable startDay. When startDay is zero, the month begins on a Sunday. The int variable days contains number of days in the month. Print a heading with the days of the week as the first line of output. The day numbers should be neatly aligned under these column headings.

+   7. We could extend the code from Exercise 6 to print a calendar for a year by nesting it within a loop that repeats the code 12 times.

+   a. Which formula would you use to compute the new start day for the next month?

+   b. Which additional information would you need to print the calendar for each month?

+   8. Write a code segment that reads all of the characters on file textData, and then outputs the percentage of the characters that are the letter 'z'.