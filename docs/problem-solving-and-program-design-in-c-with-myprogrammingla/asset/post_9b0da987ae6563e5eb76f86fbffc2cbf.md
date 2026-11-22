
### FIGURE 5.10 Sentinel-Controlled while Loop

```c
/* Compute the sum of a list of exam scores. */
#include <stdio.h>
#define SENTINEL -99
int
main(void)
{
   int sum = 0, /* output - sum of scores input so far */
       score; /* input - current score */
   /* Accumulate sum of all scores. */
   printf("Enter first score (or %d to quit)> ", SENTINEL);
   scanf("%d", &score); /* Get first score. */
   while (score != SENTINEL) {
      sum += score;
      printf("Enter next score (or %d to quit)> ", SENTINEL);
      scanf("%d", &score); /* Get next score. */
   }
   printf("\nSum of exam scores is %d\n", sum);
   return (0);
}
```

while loop to implement the sentinel-controlled loop (Fig. 5.10). It also shows that the declaration of a variable may include an initialization.

The following sample dialogue would be used to enter the scores 55, 33, and 77:

```
Enter first score (or -99 to quit)> 55
Enter next score (or -99 to quit)> 33
Enter next score (or -99 to quit)> 77
Enter next score (or -99 to quit)> -99

Sum of exam scores is 165
```

It is usually instructive (and often necessary) to question what happens when there are no data items to process. In this case, the sentinel value would be entered at the first prompt. Loop exit would occur right after the first and only test of the loop repetition condition, so the loop body would not be executed—that is, it is a loop with zero iterations. The variable sum would correctly retain its initial value of zero.

## Using a for Statement to Implement a Sentinel Loop

Because the for statement combines the initialization, test, and update in one place, some programmers prefer to use it to implement sentinel-controlled loops. The for statement form of the while loop in Fig. 5.10 follows.

```c
/* Accumulate sum of all scores. */
printf("Enter first score (or %d to quit)> ", SENTINEL);
for (scanf("%d", &score);
     score != SENTINEL;
     scanf("%d", &score)) {
   sum += score;
   printf("Enter next score (or %d to quit)> ", SENTINEL);
}
```

## Endfile-Controlled Loops

In Section 2.7, we discussed writing programs to run in batch mode using data files. A data file is always terminated by an endfile character that can be detected by the scanf function. Therefore, you can write a batch program that processes a list of data of any length without requiring a special sentinel value at the end of the data.

To write such a program, you must set up your input loop so it notices when scanf encounters the endfile character. So far we have discussed only the effect scanf has on the variables passed to it as arguments. However, scanf also returns a result value just like the functions we studied in Section 3.2. When scanf is successfully able to fill its argument variables with values from the standard input device, the result value that it returns is the number of data items it actually obtained. For example, successful execution of the scanf in the following statement gets values for the variables in its input list, part_id, num_avail, and cost, and returns a result of 3, which is assigned to input_status:

```c
input_status = scanf("%d%s%lf", &part_id, &num_avail, &cost);
```

However, if scanf runs into difficulty with invalid or insufficient data (for instance, if it comes across the letter ‘o’ instead of a zero when trying to get a decimal integer), the function returns as its value the number of data items scanned before encountering the error or running out of data. This means that for the example shown, a nonnegative value less than 3 returned by scanf indicates an error. The third situation scanf can encounter is detecting the endfile character before getting input data for any of its arguments. In this case, scanf returns as its result the value of the standard constant EOF (a negative integer).

It is possible to design a repetition statement very similar to the sentinel-controlled loop that uses the status value returned by the scanning function to control repetition rather than using the values scanned. Here is the pseudocode for an endfile-controlled loop:

- 1. Get the first data value and save input status
- 2. while input status does not indicate that end of file has been reached
  - 3. Process data value
  - 4. Get next data value and save input status

An example of such a loop is shown in Fig. 5.11, which is a batch version of the exam scores program in Fig. 5.10. The loop repetition condition

```c
input_status != EOF
```

causes loop exit after the endfile character is reached. The data file scores.txt contains the three numbers shown in the sample run.

## Infinite Loops on Faulty Data

The behavior of the scanf function when it encounters faulty data can quickly make infinite loops of the while statements in Figs. 5.10 and 5.11. For example, let's assume the user responds to the prompt

```
Enter next score (-99 to quit)>
```

in Fig. 5.10 with the faulty data 7o (the second character is the letter 'o' rather than a zero). The function scanf would stop at the letter 'o', storing just the value 7 in score and leaving the letter 'o' unprocessed. On the next loop iteration, there would be no wait for the user to respond to the prompt, for scanf would find the letter 'o' awaiting processing. However, since this letter is not part of a valid integer, the scanf function would then leave the variable score unchanged and the letter 'o' unprocessed, returning a status value of zero as the result of the function call. Because the sentinel-controlled loop of Fig. 5.10 does not use the value returned by scanf, the printing of the prompt and the unsuccessful attempt to process the letter 'o' would repeat over and over.

Even though the loop of the batch program in Fig. 5.11 does use the status value returned by scanf, it too would go into an infinite loop on faulty data. The only status value that causes this loop to exit is the negative integer meaning EOF. However, the endfile-controlled loop could be easily modified to exit when encountering the end of file or faulty data. Changing the loop repetition condition to

```c
input_status == 1
```

would cause the loop to exit on either the end of file (input_status negative) or faulty data (input_status zero). We would also need to add an if statement after the loop to decide whether to simply print the results or to warn of bad input. The code fragment in the following if statement gets and displays the bad character when input_status is not EOF.

### FIGURE 5.11 Batch Version of Sum of Exam Scores Program

```c
/*
 * Compute the sum of the list of exam scores stored in the
 * file scores.txt
 */
#include <stdio.h>

int
main(void)
{
   int sum = 0,     /* sum of scores input so far */
       score,       /* current score */
       input_status; /* status value returned by scanf */

   printf("Scores\n");

   input_status = scanf("%d", &score);
   while (input_status != EOF) {
      printf("%5d\n", score);
      sum += score;
      input_status = scanf("%d", &score);
   }

   printf("\nSum of exam scores is %d\n", sum);

   return (0);
}
```

```
Scores
55
33
77
Sum of exam scores is 165
```

## EXERCISES FOR SECTION 5.6

### Self-Check

- 1. Identify these three steps in the pseudocode that follows: the initialization of the loop control variable, the loop repetition condition, and the update of the loop control variable.
  - a. Get a value for n.
  - b. Give p the value 1.
  - c. While n is positive
    - d. Multiply p by n.
    - e. Subtract 1 from n.
  - f. Print p with a label.

- 2. What would be the behavior of the loop in Fig. 5.11 if the braces around the loop body were omitted?

### Programming

- 1. Translate the pseudocode from Exercise 1 using a while loop. Which of these three labels would it make sense to print along with the value of p?
  n*i = n! = n to the ith power =

- 2. Modify the loop in Fig. 5.4 so that it is a sentinel-controlled loop. Get an input value for pay as both the initialization and update steps of the loop. Use the value -99 as the sentinel.

- 3. Rewrite the program in Fig. 5.4 to run in batch mode with an endfile-controlled loop.

- 4. Write a program segment that allows the user to enter values and prints out the number of whole numbers and the number of values with fractional parts entered. Design this segment as a sentinel-controlled loop using zero as the sentinel value.

## 5.7 Nested Loops

Loops may be nested just like other control structures. Nested loops consist of an outer loop with one or more inner loops. Each time the outer loop is repeated, the inner loops are reentered, their loop control expressions are reevaluated, and all required iterations are performed.

EXAMPLE 5.7 The program in Fig. 5.12 contains a sentinel loop nested within a counting loop. This structure is being used to tally by month the local Audubon Club members’
