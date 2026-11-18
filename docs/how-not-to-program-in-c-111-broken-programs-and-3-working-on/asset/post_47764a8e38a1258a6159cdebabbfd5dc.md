
20 /******************************************************************
21 * second -- Demonstration of a static
22 * variable.
23 *
24 ********************************************************************/
25 int second(void)
26 {
27 static int i = 0; // Demonstration variable
28
29 return (i++);
30 }
31
32 int main()
33 {
34 int counter; // Call counter
35
36 for (counter = 0; counter < 3; counter++)
37 printf("First %d\n", first());
38
39 for (counter = 0; counter < 3; counter++)
40 printf("Second %d\n", second());
41
42 return (0);

(Next Hint 139. Answer 102.)

A church had just bought its first computer, and the staff was learning how to use it. The church secretary decided to set up a form letter to be used in a funeral service. Where the person's name was to be she put in the word "<name>". When a funeral occurred she would change this word to the actual name of the departed.

One day, there were two funerals, first for a lady named Mary, then later one for someone named Edna. So the secretary used global replace to change "<name>" to "Mary." So far so good. Next she generated the service for the second funeral by changing the word "Mary" to "Edna." That was a mistake.

Imagine the Minister's surprise when he started reading the part containing the Apostles' Creed and saw, "Born of the Virgin Edna."

## Program 3: Early Morning Surprise

This program was written by a friend of mine while we were both at college. The homework assignment was to write a matrix-multiply routine. However, the function itself had to be written in assembly language. In order to make it run as fast as possible, he used an algorithm that I designed, which vectorized the matrix.

In order to test the system, he wrote a short test function in SAIL [2]. When we tested the program, we got the wrong answers. Both of us poured over every line of that code from 8:00 p.m. until 2:00 a.m. the next morning. When we finally found the error, we both burst out laughing because it was such a silly mistake.

The program below is a simplified version of that famous code. It's written entirely in one language (C) and uses a much simpler multiplication algorithm. But the original bug still remains. What's going on?

```
1 /***************************************************************
2 * matrix-test -- Test matrix multiply *
3 ***************************************************************/
4 #include <stdio.h>
5
6 /***************************************************************
7 * matrix_multiply -- Multiply two matrixes *
8 ***************************************************************/
9 static void matrix_multiply(
10   int result[3][3], /* The result */
11   int matrix1[3][3], /* One multiplicand */
12   int matrix2[3][3] /* The other multiplicand */
13 )
14 {
15   /* Index into the elements of the matrix */
16   int row, col, element;
17
18   for(row = 0; row < 3; ++row)
19   {
20     for(col = 0; col < 3; ++col)
21     {
22       result[row][col] = 0;
23       for(element = 0; element < 3; ++element)
24       {
25         result[row][col] +=
26             matrix1[row][element] *
27             matrix2[element][col];
28       }
29     }
30   }
31 }
/******************************************************************/
* matrix_print -- Output the matrix *
*******************************************************************/
static void matrix_print(
int matrix[3][3] /* The Matrix to print */
)
{
int row, col; /* Index into the matrix */
for (row = 0; row < 3; ++row)
{
for (col = 0; col < 3; ++col)
{
printf("%o\t", matrix[row][col]);
}
printf("\n");
}
}
}
int main(void)
{
/* One matrix for multiplication */
int matrix_a[3][3] = {
{45, 82, 26},
{32, 11, 13},
{89, 81, 25}
};
/* Another matrix for multiplication */
int matrix_b[3][3] = {
{32, 43, 50},
{33, 40, 52},
{20, 12, 32}
};
/* Place to put result */
int result[3][3];
matrix_multiply(result, matrix_a, matrix_b);
matrix_print(result);
}
```

```
73       return (0);
74     }
```

(Next Hint 34. Answer 53.)

[2]SAIL was an old system programming language for the PDP-10.
The debugger was called BAIL. Later a machine independent
version of the language was created called MAIN SAIL. It pre-dated
C by several years.

## Chapter 2: Starting Out on the Wrong Foot

We were all novice programmers once. Back then, we would struggle for hours to get the simplest program to compile. But we were young and foolish and made a lot of stupid mistakes. Now we are professional programmers and we don't make dumb mistakes. We make smart ones (but we call them "professional errors").

In this chapter we present a number of programs designed to remind of your early programming mistakes, thus letting you relive experiences that you might rather forget.

## Program 4: Typical Initial Problem

A classic mathematical problem is to add the numbers 1 to 100. But this program seems come up with the wrong answer:

```
1 /******************************************************************
2  * A program to sum the numbers from 1 to 100                     *
3  * using a brute force algorithm.                                 *
4  ******************************************************************/
5 #include <iostream>
6 
7 int main()
8 {
9     int sum;   // The running sum
10    int count; // The current number
11 
12    for (count = 1; count <= 100; ++count)
13        sum += count;
14 
15    std::cout <<
16        "The Sum of the numbers " <<
17        "between 1 and 100 is " <<
18        sum << '\n';
19    return (0);
20 }
```

(Next Hint 116. Answer 51.)

One electronic assembly company was having a problem with pilferage. Thousands of electronic parts were just disappearing. The company instituted a lot of new security measures, but the shortages kept continuing. Where could all the parts be going?

Finally a janitor solved the mystery. He was up in the rafters changing a light when he came across three birds' nests. The birds had taken parts from the factory floor and used them to make their nests. It was estimated that the nests were valued at $10,000 each.

## Program 5: First Errors

Every novice programmer starts out learning about simple expressions and how to print them. But the following program is a little too simple. What's the problem?

```
1 /********************************************************************
2 * A program to answer the question of a five *
3 * year old: *
4 * "What is 2 + 2?" *
5 *********************************************************************/
6 #include <iostream>
7
8 int main()
9 {
10 int result; // Result of the addition
11
12 result = 2+2;
13 std::cout << "The answer is " << result;
14 return (0);
15 }
```

(Next Hint 251. Answer 43.)

One clever programmer came up with a way of robbing a bank. He stole about 1/2¢ from every depositor. When banks compound interest the result is not always a whole number. For example, the interest might 3.2¢ and 8.6¢. Banks routinely round this number, so 3.2 becomes 3 and 8.6 becomes 9. The result is that about half the time, the number is rounded up and the other half it's rounded down. So everything comes out roughly even.

A crooked programmer changed the algorithm to always truncate. Thus 3.2 becomes 3 and 8.6 becomes 8. This leaves a lot of fractions of cents floating around. The programmer collected these and added them to the last name in the list of accounts. Since he had opened an account in the name of ZZYMOCK, that account was his.

The thief was very clever. He stole less than one cent from everyone. And no one noticed. After all, how many people check their interest down to the last decimal point? How many people even check their interest at all?

But the fellow was caught. Seems that ZZYSKI opened up an account. Now his name was last on the list. And when he got his first statement he was rather surprised to learn that he was getting $38,238.83 in interest on a $200 account.
