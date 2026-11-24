Partial, and Undone. When an item is created, it enters the Undone list. When its status is changed, it moves to one of the other lists as appropriate. Choose the approach that you prefer, and implement the application using proper style, effective prompts, and sufficient documentation.

+   3. Many instructors like to see the distribution of scores on an exam before they assign grades. You're working for an art history professor who has asked you to develop a program that will read all of the scores from an exam and print out a bar chart that shows their distribution. The range of the scores varies from exam to exam, and there are at most 250 students in the class. Use or modify the `SortedList` class from this chapter as necessary to help you do this task. The integer scores are entered into a file called `exams.dat` in random order. Your program's job is to read in the data, sort it, and output a bar chart with one * (star) for each exam that has a particular score. The first bar in the chart should be the highest score, and the last bar in the chart should be the lowest score. Each line of output should start with the score value, followed by the appropriate number of stars. When there is a score value that didn't appear on any exams, just output the value and no stars, then go to the next line.

+   4. Enhance the program in Problem 3 as follows: The data file now contains a score and a name. Modify the `SortedList` class so that it uses a structure consisting of the score and the name as its fields. The program should input the file data into the modified list. In addition to displaying the bar chart, the program should output the sorted list to a file called `byscore.dat`.

+   5. You've gathered lots of email addresses from a variety of sources, and now you want to send out a mass mailing to all of the addresses. However, you don't want to send out duplicate messages. All of the email addresses (represented as strings) have been combined on a single file called `rawlist.dat`. You need to write a program that reads all of the addresses and discards any that have been previously input. Use one of the list classes from this chapter, modifying it as necessary to work with string data, and to deal with as many as 1000 items. After all of the data have been read, output the new mailing list to a file called `cleanlist.dat`.

+   6. You're working for the state vehicle registry, and it just has been discovered that the people who make the license plates have been mistakenly producing occasional duplicates. You have a file (`platesmade.dat`) containing a list of plate numbers, which are recorded as the license plates are made. You need to write a program that reads this file and identifies any duplicates in the list so that notices can be sent to recall them. The plate numbers, which consist of letters and numbers, should be stored as strings. Output the duplicates into a file called `recallplates.dat`. Use the `SortedList` class from this chapter to help you in writing this application, modifying it if necessary.

# Case Study Follow-Up

+   1. Which of the two implementations of the statistics program (Chapter 11 or Chapter 13) do you think is clearer? Why?

+   2. For which function did `StatisticsList` not ensure the preconditions? Correct this error and rerun the driver, being sure to test whether the precondition is checked.

+   3. Write a test plan for the statistics program.

+   4. Is the `StatisticsList` class mutable? Explain your answer.