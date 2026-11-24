
## Analysis

The pseudo code of the algorithm and the loop control analysis is shown in Figure 5.39.

| Pseudo code |
| --- |
| Counter N = 1; |
| Input x; |
| Largest = x; |
| When (N < 10) |
| Input x; |
| If (Largest < x) Largest = x; |
| Increase N by 1; |
| Output Largest; |

- Initial value
- Condition
- Increment

Figure 5.39: Loop in the maximum score problem.

A counter N is used to count the number of score inputs. The loop keeps executing while N < 10. In the loop body, the work to be done includes score inputting, comparing with the largest number Largest and increment of counter N.

The increment of N changes the value used in the loop condition. N is called the loop control variable, which has the following features: it has an initial value, it is used in the condition check, and its value changes in the loop.

## Example 5.10 Sum of scores in the scoring problem

The detailed problem description is as follows: enter a series of positive integers through the keyboard, compute and display the sum of them. Suppose that users use “-1” to mark “the end of data input.”

### Analysis

The pseudo code and the loop control analysis are given in Figure 5.40. The condition of loop execution is whether the input is -1. The work to be done in the loop is repeatedly adding the input score. The newly input x changes the value in the loop condition. Herein x is the loop control variable that has an initial value, is used in the condition check, and is updated in the loop.

| Pseudo code |
| --- |
| Input a number x; |
| Accumulated sum = 0; |
| When (x is not equal to -1) |
| sum = sum + x; |
| Input number x; |
| Output sum |

- Initial value
- Condition
- Increment

Figure 5.40: Loop in the sum problem.

## 5.4.2 Three key elements of loops

After studying these examples of loops, we find that whether the loop is executed is determined by the loop control variable, which has three key elements as shown in Figure 5.41. The work to be done in the loop is a set of statements that are executed repeatedly, which is called the loop body in C.

- (1) Initial condition: the initial value of loop control variable when the loop is started
- (2) Execution condition: the condition that controls whether the loop enters next iteration
- (3) Increment: how loop control variable is updated after each iteration

A group of statements that are repeatedly executed construct the loop body.

Figure 5.41: Three key elements of loops and the concept of loop body.

We shall now analyze and extract key elements in one of the loop examples above.

## Example 5.11 Reanalyze the grade processing problem

Analyze the three key elements of loops in the grade processing problem.

### Analysis

The pseudo code was given in Figure 5.38.

First, it is clear that the loop control variable is the number of data inputs. The initial condition is the initial value of the number of data inputs, which should be 0 based on the logic of the problem although it is not explicitly given in the pseudo code.

The execution condition is whether the number of inputs is less than the number of students, whereas the loop increment is the increment of the number of inputs.

Hence, the complete description of the algorithm now includes all three key elements of loops with the addition of initial condition. The refined pseudo code is shown in Figure 5.42.

| | |
| --- | --- |
| Initial condition | Number of inputs = 0 |
| Execution condition | Number of inputs is less than number of students |
| Increment | Increase number of inputs by 1 |

| Original pseudo code | Refined pseudo code |
| --- | --- |
| When (number of inputs is less than number of students) | Number of inputs = 0 |
| Input student ID and grade | While (number of inputs is less than number of students) |
| Add grade to sum | Input student ID and grade |
| Output student ID and grade | Add grade to sum |
| Output average grade. | Output student ID and grade |
| | Increase number of inputs by 1 |
| | Output student ID and grade |
| | Output average grade |

Figure 5.42: Key elements analysis of the loop in the grade processing problem.

Based on the discussion above, we may summarize the general flow of loops with three key elements as a flowchart as shown in Figure 5.43. An algorithm should contain all three key elements as long as a loop is involved. Otherwise, the algorithm description is incomplete.

![](img/772f8aeccce60322b21dbce7b9119810_225_0.png)

Figure 5.43: General form of flow of loops.

## 5.4.3 Loop statements

We have learned in the chapter “Introduction to Programs” that there are two categories of loops based on whether the loop body is executed before the condition check. They are while loops and do-while loops.

Syntactically, C has four statements that can be used to implement loops. As shown in Figure 5.44, there are goto loops, while loops, do-while loops, and for loops. We shall focus on the last three in the following sections.

![](img/772f8aeccce60322b21dbce7b9119810_225_1.png)

Figure 5.44: Loop statements in C.

## 5.5 While loops

### 5.5.1 Syntax of while loops

The syntax and flowchart of while statements in C are shown in Figure 5.45. One can learn the execution process of while loops by observing the flowchart: if the expression evaluates to true, the loop body is executed. Otherwise, the loop is skipped.

The three key elements are not clearly shown in the syntax of while loops, so programmers should look for them based on characteristics of loops used in practical problems. Otherwise, their code would not be complete. We shall learn this again in subsequent examples.

![](img/772f8aeccce60322b21dbce7b9119810_226_0.png)

Figure 5.45: Syntax and representation of while loop.

### 5.5.2 Validation of necessity of the key elements

## Example 5.12 Printing numbers with a pattern 2, 4, 6, 8, 10 using while loop

### Analysis

- 1. Problem analysis We first do a tabular analysis on the data we are going to process as shown in Figure 5.46. Clearly, there is a correspondence between the number being printed and the number of prints i. This is a loop process that when i becomes 4.

| Number of prints i | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- |
| printf | 2 | 4 | 6 | 8 | 10 | End |

Figure 5.46: Data analysis of printing numbers with a pattern using while loop.

What are the three key elements in this case? It is easy to see that the elements are as shown in Figure 5.47. The initial value is 1, the execution condition is i < 6 and the increment is increasing by 1.

| | |
| --- | --- |
| Initial condition | i = 1 |
| Execution condition | i < 6 |
| Increment | i++ |

Figure 5.47: Three key elements of printing numbers with a pattern using while loop.

### 2. Algorithm description

Based on the key elements, we can write the following pseudo code and draw the flowchart shown in Figure 5.48. Comparing these two, we can infer that i less than 6 is the loop execution condition and the loop body is composed of printing i + 2 and increments i by 1. The initial value of the loop control variable i is not shown in the flowchart.

We can test what happens if we forget to initialize i when running the program.

| Pseudo code |
| --- |
| Number of prints i = 1 |
| while number of prints i < 6 |
| Print "i*2" |
| Increase i by 1 |

![](img/772f8aeccce60322b21dbce7b9119810_227_0.png)

> What will happen if we don't initialize i = 1 before the loop?

Figure 5.48: Pseudo code and flowchart of printing numbers with a pattern using while loop.

### 3. Implementation and debugging

The complete implementation can be found in Figure 5.49. Before debugging, it is vital to determine what to examine. Notably, we want to focus on:

- the entire loop from the beginning to the end,
- what happens if we do not initialize i,
- what happens if we initialize i, and
- what is the value of i when the loop ends.

```
//Use while loop to print 2, 4, 6, 8, 10
#include <stdio.h>

int main(void)
{
    int i;

    // int i=1;
    while (i < 6)
    {
        printf( " %d ",2*i );
        i++;
    }
    return 0;
}
```

| Key points in debugging |
| --- |
| The entire loop from the beginning to the end |
| i is not initialized |
| i is initialized |
| Value of i when the loop ends |

Figure 5.49: Implementation and key points in debugging.
