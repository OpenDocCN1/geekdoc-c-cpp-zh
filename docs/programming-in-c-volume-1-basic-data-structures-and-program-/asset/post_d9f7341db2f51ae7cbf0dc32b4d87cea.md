
(8) [Software testing]
Which of the following statements is wrong about software testing? ( )
A) We must follow the testing plan to eradicate randomness.
B) We should select test data randomly.
C) We should select test data meticulously.
D) Software testing is an important way to guarantee software quality.

## 2.8.2 Fill in the tables

### (1) [Finding the maximum]
Based on the flow of the maximum finding algorithm, fill in the table in Figure 2.42 with the current value of Max in each iteration.
The input data: 12, -3, 25, 120, 0, 20.

| Iteration | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|
| Max | | | | | | |

Figure 2.42: Algorithms: fill in the tables question 1.

### (2) [Finding the minimum]
Based on the flow of the minimum finding algorithm, determine whether we need to update the value of Min in each iteration and fill in the table in Figure 2.43.
The input data: 12, -3, 25, 120, 0, 20

| Iteration | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|
| Update | | | | | | |

Figure 2.43: Algorithms: fill in the tables question 2.

### (3) [Sequential search]
Based on the flow of sequential search, fill in the table in Figure 2.44 with the number of comparisons needed to find 33.
Note: we look for the number in the sequence sequentially.

| Data to be searched | 32 | 13 | 65 | 77 | 33 | 71 | 93 |
|---|---|---|---|---|---|---|---|

Figure 2.44: Algorithms: fill in the tables question 3.

### (4) [Binary search]
Based on the flow of binary searching, determine whether we can find 33 in the numbers given and fill in the table in Figure 2.45.

| Data to be searched | 71 | 32 | 13 | 33 | 93 | 65 | 77 |
|---|---|---|---|---|---|---|---|

Figure 2.45: Algorithms: fill in the tables question 4.

### (5) [Recursion]
A monkey picked several peaches on day 1. He ate half of them and ate another later. On day 2, he ate half of the remaining and ate another later. He did this in the following days as well. On day 5, he had only one peach left before eating. Please fill in the table in Figure 2.46.

| Day | 5 | 4 | 3 | 2 | 1 |
|---|---|---|---|---|---|
| Number of remaining peaches | | | | | |

Figure 2.46: Algorithms: fill in the tables question 5.

## 2.8.3 Algorithm design

Describe an algorithm for each problem below in the form of pseudo code or flowchart.

- (1) Design an algorithm for each of the following problems:
  - a) Read two numbers from keyboard input, compute and display the sum of them.
  - b) Read two numbers from keyboard input, figure out and display the larger one of them.
  - c) Read n positive numbers from keyboard input, compute their sum.
- (2) Read several nonzero real numbers, count the number of positive ones and the number of negative ones. The algorithm terminates upon receiving 0.
- (3) Read a five-digit integer, and determine whether it is a palindromic number.
- (4) A natural number (1, 2, 3, 4, 5, 6, etc.) is called a prime number (or a prime) if it is greater than 1 and cannot be written as the product of two smaller natural numbers. For example, 2, 3, 5, and 7 are prime numbers, whereas 4, 6, 8, and 9 are not. Write an algorithm that determines whether a natural number is a prime.
- (5) In the Fibonacci sequence, each number is the sum of two preceding ones. The first few numbers in the sequence are 0, 1, 1, 2, 3, 5, 8, 13, 21... Write an algorithm to compute the nth Fibonacci number.

- (6) Charges of a telecommunication company are as follows: local calls cost ¥0.22 per minute if the call lasts less than 3 min; if a call lasts more than 3 min, the part which exceeds 3 min costs ¥0.1 per minute (or part thereof). Design an algorithm to compute charges.

- (7) Five people are sitting together. When asked about their age, the fifth person says he is two years older than the fourth person. The fourth person says he is two years older than the third. The third person says he is 2 years older than the second, who is 2 years older than the first. The first person answers that he is 10. How old is the fifth person? Figure out a universal computation formula and algorithm (using recursion).

## 3 Basic data types

- Main contents
  - Basic data types, the essence of types, storage mechanism of integers, and floating-point numbers
  - Definition of variables, referencing method, and their way of storage in memory
  - Operators and their usage, the concept of expressions, categorization of results of operations
  - Summary of data elements

- Learning objectives
  - Understand and master concept of data types, data storage, data referencing, and data operation
  - Know how to use common operators and expressions
  - Understand and master the usage of constants and variables

### 3.1 Constants and variables

At the checkout in supermarkets, we are given a receipt by a cashier, on which information of our purchases is written as shown in Figure 3.1.

The column total is computed by multiplying per-unit price with quantity, where the per-unit price is a constant and quantity is a variable. Some values are fixed, whereas others keep changing in many problems. For example, we have speed, time, and distance in moving object problems. In circles, we have a radius, perimeter, and Pi. In the shopping example above, we have the number of purchased goods, per-unit price, and total.

Data in programs can be categorized into two types based on how they are used: constants and variables. The value of a constant cannot be modified during the execution of programs, whereas the value of a variable can be changed during execution.

### 3.1.1 Constants

There are two kinds of constants: literals and symbolic constants. One can use literal constants directly in programs as needed without having to define in advance. However, if a constant is used multiple times in a program, we can use a symbolic constant instead to allow easy modification. In this case, we only need to modify once if we need to change the value of the constant. Symbolic constants should be defined before being used. To define one, we need to use the define macro. For example, #define LEN 128 means that every occurrence of LEN represents 128. More on macros will be covered in the chapter "Preprocessing."

#### Case Study

#### Shopping receipt

| Item Name | Price Per-Unit | Quantity | Total |
| :--- | :--- | :--- | :--- |
| Notebook | 15.60 | 1 | 15.60 |
| Battery | 8.00 | 2 | 16.00 |
| Bread | 3.60 | 2 | 7.20 |
| Milk | 26.80 | 1 | 26.80 |
| Subtotal | | 6 | 65.60 |
| Discount | 3.60 | Total | 62.00 |
| Received | 100.00 | Change | 38.00 |

![](img/772f8aeccce60322b21dbce7b9119810_111_0.png)

Figure 3.1: Shopping receipt.

#### Example 3.1 Example of constants in programs

The per-unit price of a notebook is ¥15.6. Write a program that outputs the per-unit price and total price of two notebooks.

```
01 #include <stdio.h>
02 #define PRICE 15.6 //Define symbolic constant PRICE which represents 15.6
03 int main(void)
04 {
05 printf("Per-unit price: %f\n", PRICE); //PRICE - symbolic constant
06 printf("Total: %f\n", PRICE*2); //2 - literal
07 return 0;
08 }
```

On line 2, we use macro define to define the symbolic constant PRICE. Thus, every occurrence of PRICE in the program, in lines 5 and 6 for instance, represents value 15.6. To update the price, we can simply modify line 2. This way of representation is more precise than using numeral 15.6 and improves the readability of our program.

#### Good habit in programming

Instead of numerals, we should use meaningful symbols for constants related to the physical world or with physics meaning. In C language, this is done by using meaningful enumerations or macros. The concept of enumerations will be introduced in the chapter "Composite Data Types."

C has many types of constants as shown in Figure 3.2.

Integer numerals include decimal, octal, and hexadecimal numerals. Decimal numerals are the ones we are familiar with. The octal numeral system only uses digits 0–7 and an octal number is prefixed with 0 to distinguish from decimal numbers. The hexadecimal numeral system uses symbols "0" to "9" to represent values zero to
