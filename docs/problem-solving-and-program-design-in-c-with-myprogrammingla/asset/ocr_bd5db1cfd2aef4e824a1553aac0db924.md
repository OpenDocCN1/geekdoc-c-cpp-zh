# Using a for Statement to Implement a Sentinel Loop

Because the for statement combines the initialization, test, and update in one place, some programmers prefer to use it to implement sentinel-controlled loops. The for statement form of the while loop in Fig. 5.10 follows.

```
/* Accumulate sum of all scores. */
printf("Enter first score ( or d to quit) > ", SENTINEL);
for (scanf("%d", &score);
score == SENTINEL;
scanf("%d", &score)) {
sum += score;
printf("Enter next score ( d to quit) > ", SENTINEL);
}
```

# Endfile-Controlled Loops

In Section 2.7, we discussed writing programs to run in batch mode using data files. A data file is always terminated by an endfile character that can be detected by the scanf function. Therefore, you can write a batch program that processes a list of data of any length without requiring a special sentinel value at the end of the data.

To write such a program, you must set up your input loop so it notices when scanf encounters the endfile character. So far we have discussed only the effect scanf has on the variables passed to it as arguments. However, scanf also returns a result value just like the functions we studied in Section 3.2. When scanf is successfully able to fill its argument variables with values from the standard input device, the result value that it returns is the number of data items it actually obtained. For example, successful execution of the scanf in the following statement gets values for the variables in its input list, part_id, num_avail, and cost, and returns a result of 3, which is assigned to input_status:

```
input_status = scanf("%d%s%lf", &part_id, &num_avail, &cost);
```

However, if scanf runs into difficulty with invalid or insufficient data (for instance, if it comes across the letter ‘o’ instead of a zero when trying to get a decimal integer), the function returns as its value the number of data items scanned before encountering the error or running out of data. This means that for the example shown, a nonnegative value less than 3 returned by scanf indicates an error. The third situation scanf can encounter is detecting the endfile character before getting input data for any of its arguments. In this case, scanf returns as its result the value of the standard constant EOF (a negative integer).

It is possible to design a repetition statement very similar to the sentinel-controlled loop that uses the status value returned by the scanning function to