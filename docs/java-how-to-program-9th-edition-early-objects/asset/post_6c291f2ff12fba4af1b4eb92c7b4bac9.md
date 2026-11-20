
- a) z = x++ + y;
- b) if ( count > 10 )
- System.out.println( "Count is greater than 10" );
- c) total = --x;
- d) q %= divisor;
- q = q / divisor;

- a) int sum;
- int x;
- b) x = 1;
- c) sum = 0;
- d) sum += x; or sum = sum + x;
- e) System.out.printf( "The sum is: %d\n", sum );

The program is as follows:

```
1 // Exercise 4.6: Calculate.java
2 // Calculate the sum of the integers from 1 to 10
3 public class Calculate
4 {
5 public static void main( String[] args )
6 {
7 int sum;
8 int x;
9 x = 1; // initialize x to 1 for counting
10 sum = 0; // initialize sum to 0 for totaling
11 while ( x <= 10 ) // while x is less than or equal to 10
12 {
13 sum += x; // add x to sum
14 ++x; // increment x
15 } // end while
16 System.out.printf( "The sum is: %d\n", sum );
17 } // end main
18 } // end class Calculate
```

```
The sum is: 55
```

## 4.7 product = 25, x = 6

- a) Error: The closing right brace of the while statement’s body is missing.
- Correction: Add a closing right brace after the statement ++c;.
- b) Error: The semicolon after else results in a logic error. The second output statement will always be executed.
- Correction: Remove the semicolon after else.

The value of the variable z is never changed in the while statement. Therefore, if the loop-continuation condition ( z >= 0 ) is true, an infinite loop is created. To prevent an infinite loop from occurring, z must be decremented so that it eventually becomes less than 0.

## Exercises

4.10 Compare and contrast the if single-selection statement and the while repetition statement. How are these two statements similar? How are they different?

4.11 Explain what happens when a Java program attempts to divide one integer by another. What happens to the fractional part of the calculation? How can you avoid that outcome?

4.12 Describe the two ways in which control statements can be combined.

4.13 What type of repetition would be appropriate for calculating the sum of the first 100 positive integers? What type would be appropriate for calculating the sum of an arbitrary number of positive integers? Briefly describe how each of these tasks could be performed.

4.14 What is the difference between preincrementing and postincrementing a variable?

4.15 Identify and correct the errors in each of the following pieces of code. [Note: There may be more than one error in each piece of code.]

- a) if ( age >= 65 );
- System.out.println( "Age is greater than or equal to 65" );
- else
- System.out.println( "Age is less than 65" );

- b) int x = 1, total;
- while ( x <= 10 )
- {
- total += x;
- ++x;
- }

- c) while ( x <= 100 )
- total += x;
- ++x;

- d) while ( y > 0 )
- {
- System.out.println( y );
- ++y;
- }

4.16 What does the following program print?

```
// Exercise 4.16: Mystery.java
public class Mystery
{
   public static void main( String[] args )
   {
      int y;
      int x = 1;
      int total = 0;

      while ( x <= 10 )
      {
         y = x * x;
         System.out.println( y );
         total += y;
         ++x;
      } // end while

      System.out.printf( "Total is %d\n", total );
   } // end main
} // end class Mystery
```

For Exercise 4.17 through Exercise 4.20, perform each of the following steps:

- a) Read the problem statement.
- b) Formulate the algorithm using pseudocode and top-down, stepwise refinement.
- c) Write a Java program.
- d) Test, debug and execute the Java program.
- e) Process three complete sets of data.

### 4.17 (Gas Mileage)
Drivers are concerned with the mileage their automobiles get. One driver has kept track of several trips by recording the miles driven and gallons used for each tankful. Develop a Java application that will input the miles driven and gallons used (both as integers) for each trip. The program should calculate and display the miles per gallon obtained for each trip and print the combined miles per gallon obtained for all trips up to this point. All averaging calculations should produce floating-point results. Use class Scanner and sentinel-controlled repetition to obtain the data from the user.

### 4.18 (Credit Limit Calculator)
Develop a Java application that determines whether any of several department-store customers has exceeded the credit limit on a charge account. For each customer, the following facts are available:

- a) account number
- b) balance at the beginning of the month
- c) total of all items charged by the customer this month
- d) total of all credits applied to the customer’s account this month
- e) allowed credit limit

The program should input all these facts as integers, calculate the new balance (= beginning balance + charges – credits), display the new balance and determine whether the new balance exceeds the customer’s credit limit. For those customers whose credit limit is exceeded, the program should display the message “Credit limit exceeded”.

### 4.19 (Sales Commission Calculator)
A large company pays its salespeople on a commission basis. The salespeople receive $200 per week plus 9% of their gross sales for that week. For example, a salesperson who sells $5000 worth of merchandise in a week receives $200 plus 9% of $5000, or a total of $650. You’ve been supplied with a list of the items sold by each salesperson. The values of these items are as follows:

| Item | Value |
| --- | --- |
| 1 | 239.99 |
| 2 | 129.75 |
| 3 | 99.95 |
| 4 | 350.89 |

Develop a Java application that inputs one salesperson’s items sold for last week and calculates and displays that salesperson’s earnings. There’s no limit to the number of items that can be sold.

### 4.20 (Salary Calculator)
Develop a Java application that determines the gross pay for each of three employees. The company pays straight time for the first 40 hours worked by each employee and time and a half for all hours worked in excess of 40. You’re given a list of the employees, their number of hours worked last week and their hourly rates. Your program should input this information for each employee, then determine and display the employee’s gross pay. Use class Scanner to input the data.

### 4.21 (Find the Largest Number)
The process of finding the largest value is used frequently in computer applications. For example, a program that determines the winner of a sales contest would input the number of units sold by each salesperson. The salesperson who sells the most units wins the contest. Write a pseudocode program, then a Java application that inputs a series of 10 integers and determines and prints the largest integer. Your program should use at least the following three variables:

- a) counter: A counter to count to 10 (i.e., to keep track of how many numbers have been input and to determine when all 10 numbers have been processed).
- b) number: The integer most recently input by the user.
- c) largest: The largest number found so far.

## 4.22 (Tabular Output)
Write a Java application that uses looping to print the following table of values:

| N | 10*N | 100*N | 1000*N |
|---|---|---|---|
| 1 | 10 | 100 | 1000 |
| 2 | 20 | 200 | 2000 |
| 3 | 30 | 300 | 3000 |
| 4 | 40 | 400 | 4000 |
| 5 | 50 | 500 | 5000 |

## 4.23 (Find the Two Largest Numbers)
Using an approach similar to that for Exercise 4.21, find the two largest values of the 10 values entered. [Note: You may input each number only once.]

## 4.24 (Validating User Input)
Modify the program in Fig. 4.12 to validate its inputs. For any input, if the value entered is other than 1 or 2, keep looping until the user enters a correct value.

## 4.25 What does the following program print?

```
// Exercise 4.25: Mystery2.java
// Mystery class Mystery2.
public class Mystery2
{
   public static void main( String[] args )
   {
      int count = 1;

      while ( count <= 10 )
      {
         System.out.println( count % 2 == 1 ? "*****" : "++++++++" );
         ++count;
      } // end while
   } // end main
} // end class Mystery2
```

## 4.26 What does the following program print?

```
// Exercise 4.26: Mystery3.java
// Mystery class Mystery3
public class Mystery3
{
   public static void main( String[] args )
   {
      int row = 10;
      int column;

      while ( row >= 1 )
      {
         column = 1;

         while ( column <= 10 )
         {
            System.out.print( row % 2 == 1 ? "<" : ">" );
            ++column;
         } // end while

         --row;
         System.out.println();
      } // end while
   } // end main
} // end class Mystery3
```
