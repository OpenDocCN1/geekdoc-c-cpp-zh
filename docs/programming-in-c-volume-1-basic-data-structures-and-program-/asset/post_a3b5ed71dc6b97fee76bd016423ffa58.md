
### (1) Without initialization

In Figure 5.50, i is not initialized. Its value turns out to be a random negative number with a large absolute value. As a result, the output of 2*i is not the expected value 2 and the loop is executed far more than five times. With this value of i, the loop will not terminate until i is greater than 6 after over 800 million iterations.

![](img/772f8aeccce60322b21dbce7b9119810_228_0.png)

Figure 5.50: Loop control variable not initialized.

### (2) With initialization

In Figure 5.51, i is initialized to 1. In Figure 5.52, its value becomes 2 in the second iteration. In Figure 5.53, its value reaches 6 when the loop is completed. This proves that the loop body has been executed five times.

![](img/772f8aeccce60322b21dbce7b9119810_228_1.png)

Figure 5.51: Loop control variable initialized 1.

```c
#include <stdio.h>
int main(void)
{
// int i;
int i=1;
while (i < 6)
{
printf( " %d ",2*i );
i++;
}
return 0;
}
```

| Name | Value |
| :--- | :--- |
| i | 2 |
| 2*i | 4 |

Figure 5.52: Loop control variable initialized 2.

```c
#include <stdio.h>
int main(void)
{
// int i;
int i=1;
while (i < 6)
{
printf( " %d ",2*i );
i++;
}
return 0;
}
```

| Name | Value |
| :--- | :--- |
| i | 6 |
| 2*i | 12 |

Figure 5.53: Loop control variable initialized 3.

## 4. Conclusion

Using the debugger, we can conclude that the three key elements must work together to ensure the loop body is executed a desired number of times. It is uncertain how many times the loop will be executed if the loop variable is not initialized.

## Example 5.13 Scoring problem with known number of judges

Type in scores given by eight judges, output the sum and average.

### [Analysis]

### 1. Algorithm design

The pseudo code is shown in Figure 5.54.

| Algorithm description in pseudo code |
|---|
| Initialize the sum to be 0 |
| Initialize the counter to be 0 |
| while counter < 8 |
| Input next score |
| Add the score to the sum |
| Counter increases by 1 |
| The average is sum divided by 8 |
| Output the sum and average |

Figure 5.54: Algorithm of scoring problem with known number of judges.

### 2. Program Implementation

```c
#include <stdio.h>
int main(void)
{
  int counter; //Counter
  int grade; //Score
  int total; //Sum
  int average; //Average

  //Initialization phase
  total = 0; //Initialize sum
  counter = 0; //Initialize counter

  //Processing phase
  while ( counter < 8 ) //8 iterations
  {
    printf( "Enter grade: " ); //Input prompt
    scanf( "%d", &grade ); //Read score
    total = total + grade; //Add score to sum
    counter = counter + 1; //Counter increases by 1
  }

  average = total / 8;
  printf( "Total is %d\n", total );
  printf( "average is %d\n", average );

  return 0;
}
```

### Think and discuss Is variable initialization necessary?

Why is initialization necessary for some variables but not for the others?

### Discussion.

Beginners often ignore this problem, but ignoring it can lead to errors in program results. In the program above, variables counter and total need initialization, whereas grade and average do not. Variables that need initialization are those that need a value before being used the first time. Their values affect the following computation. In other words, the first operation on them is a “read operation.” Initialization is not necessary for variables that are first used in “write operations.”

## Example 5.14 Scoring problem with unknown number of judges

Type in scores given by several judges, output the average score.

### [Algorithm]

### 1. Algorithm design

As the number of judges is unknown in this problem, we need to reconsider the condition of loop execution. We can use a number that is not a normal score as the termination mark for score input, for example, “-1.” Then we can write out the pseudo code shown in Figure 5.55.

| Algorithm description in pseudo code |
| --- |
| Initialize the sum to be 0 |
| Initialize the counter to be 0 |
| Enter a score |
| while input data is not the termination mark |
| Enter a score |
| Add the score to the sum |
| Increase the counter by 1 |
| Average=sum/counter |
| Output the average |

Figure 5.55: Algorithm of the scoring problem with an unknown number of judges.

### 2. Testing and refinement of the program

What cases we need to consider when testing the algorithm given in Figure 5.55?
We should consider normal and abnormal cases.

- (1) Normal case: The first input is a score.

- (2) Abnormal case: The first input is the termination mark. In this case, the loop body of the while loop would not be executed, thus the value of the counter is 0. This leads to a division by 0 situation when computing the average, which is a severe logic error and will cause the program to crash.

### Programming error

If we have not initialized the counter or the sum, the program result may be incorrect. This is a logic error.

The refined pseudo code is given in Figure 5.56. Readers should implement the program themselves.

| Algorithm description in pseudo code |
| --- |
| Initialize the sum to be 0 |
| Initialize the counter to be 0 |
| Enter a score |
| while input data is not the termination mark |
| Enter a score |
| Add the score to the sum |
| Increase the counter by 1 |
| if counter is not 0 |
| Average=sum/counter |
| Output the average |
| Else output "No input" |

Figure 5.56: Refined algorithm of the scoring problem with an unknown number of judges.

## 5.5.3 Example of while loops

### Example 5.15 Calculate the sum of integers

Type in a series of positive integers, compute and display the sum of them. Suppose users type in "-1" to indicate "end of input."

### [Analysis]

### 1. Problem analysis

Computing the sum is the process of adding numbers repeatedly, whose algorithm was given in the section "Representation of Algorithms." As a loop exists in the algorithm, there should be the three key elements of the loop as shown in Figure 5.57. However, the key elements, in this case, are not as easy to identify as those in the example "printing numbers with a pattern."
It is clear that the loop execution condition is x is not equal to -1.
What is the initial condition of this loop? Because the loop execution condition checks the value of x, it should exist before doing the check. Hence, the initial condition should be "input the value of x."
The increment of loop is done inside the loop body. The value of x we input has been used at the beginning of the loop, thus we need to enter another value for x before rechecking the execution condition. Hence, the increment here is "re-input the value of x."

![](img/772f8aeccce60322b21dbce7b9119810_232_0.png)

Figure 5.57: Key elements of the loop in calculating the sum of integers.

### 2. Algorithm description and program implementation

Given the second refinement, we can write the corresponding program statements and eventually convert them to a complete program as shown in Figure 5.58.

| Second refinement | Program statements |
|---|---|
| Accumulated sum x=0; | sum=0; |
| Input a number x; | scanf("%d",&x); |
| When (x is not equal to -1) | while (x != -1) |
| sum = sum+x; | { sum=sum+x; |
| Input number x; | scanf("%d",&x); |
| Output sum | printf("sum=%d",sum); |

```c
#include <stdio.h>
int main(void)
{
 int x, sum=0;
 scanf("%d",&x);
 while (x != -1)
 {
 sum=sum+x;
 scanf("%d",&x);
 }
 printf("sum=%d",sum);
 return 0;
}
```

Figure 5.58: Program of computing sum of integers.

## Example 5.16 Read and analyze a program

Analyze the execution process of the following program, describe the intermediate value of the key variable and the final result of the program, and eventually figure out the functionality of the program.

```c
int main(void)
{
 char ch;

 while ((ch=getchar())!='e')
 putchar(('A'<=ch && ch<='Z') ? ch-'A'+'a' : ch);

 putchar('\n');
 return 0;
}
```

### [Analysis]

### 1. Make a table of the key variable

The variable used inside the loop in this example is ch, where the output is controlled by expression ('A' <= ch && ch <= 'Z') and done by character output function. We can list them in Figure 5.59 and use an uppercase letter, a lowercase letter, a nonletter character, and a predetermined termination mark as input data.
