
```java
inputStr = JOptionPane.showInputDialog
("Enter the number of adult tickets sold"); //Step 7
noOfAdultTicketsSold = Integer.parseInt(inputStr); //Step 8

inputStr = JOptionPane.showInputDialog
("Enter the number of child tickets sold"); //Step 9
noOfChildTicketsSold = Integer.parseInt(inputStr); //Step 10

inputStr = JOptionPane.showInputDialog
("Enter the percentage of the donation"); //Step 11
percentDonation = Double.parseDouble(inputStr); //Step 12

grossAmount = adultTicketPrice * noOfAdultTicketsSold +
childTicketPrice * noOfChildTicketsSold; //Step 13

amountDonated = grossAmount * percentDonation / 100; //Step 14
netSaleAmount = grossAmount - amountDonated; //Step 15

outputStr = "Movie Name: " + movieName + "\n"
+ "Number of Tickets Sold: "
+ (noOfAdultTicketsSold +
noOfChildTicketsSold) + "\n"
+ "Gross Amount: $"
+ String.format("%,.2f", grossAmount) + "\n"
+ "Percentage of the Gross Amount Donated: "
+ String.format("%,.2f%%,", percentDonation) + "\n"
+ "Amount Donated: $"
+ String.format("%,.2f", amountDonated) + "\n"
+ "Net Sale Amount: $"
+ String.format("%,.2f", netSaleAmount); //Step 16

JOptionPane.showMessageDialog(null, outputStr,
"Ticket Sales Data",
JOptionPane.INFORMATION_MESSAGE); //Step 17
System.exit(0); //Step 18
}
```

### Sample Run: (In this sample run, the user input is in the input dialog boxes.)

![](img/385f0ac1812333f7bf8ea10e955cbe13_196_0.png)

FIGURE 3-15 Sample run of movie sales program

In this output (see Figure 3-15), the first six dialog boxes (from left to right) get the necessary data to generate the last message dialog box.

## PROGRAMMING EXAMPLE: Student Grade

Write a program that reads a student's first and last names followed by five test scores. The program should output the student's first name, last name, the five test scores, and the average test score. Output the average test score with two decimal places.

The data to be read is stored in a file named test.txt; the output should be stored in a file named testavg.out.

Input: A file containing the student's first name, last name, and the five test scores

Output: The student's first name, last name, five test scores, and the average of the five test scores, saved to a file

## PROBLEM ANALYSIS AND ALGORITHM DESIGN

To find the average of the five test scores, you add the test scores and divide the sum by 5. The input data is in the following form: the student's first name, followed by the last name, followed by the five test scores. Therefore, we read the student's first name, followed by the last name, followed by the five test scores. This problem analysis translates into the following algorithm:

- 1. Get the student's first name, last name, and the five test scores.
- 2. Output the student's first name, last name, and the five test scores.
- 3. Calculate the average.
- 4. Output the average.

You output the average test score in the fixed-decimal format with two decimal places.

## VARIABLES

The program needs to read a student's first name, last name, and five test scores. Therefore, you need two variables to store the student's first name and last name, and five variables to store the five test scores. To find the average, you must add the five test scores and then divide the sum by 5. Thus, you also need a variable to store the average test score. Furthermore, because the input data is in a file and the output is to be stored in a file, you must declare and initialize the appropriate variables. The program needs at least the following variables:

```java
double test1, test2, test3, test4, test5; //variables to store
                                     //five test scores
double average; //variable to store average test score
String firstName; //variable to store the first name
String lastName; //variable to store the last name
Scanner inFile = new Scanner(new FileReader("test.txt"));
PrintWriter outFile = new PrintWriter("testavg.out");
```

## MAIN ALGORITHM

In the preceding sections, we analyzed the problem and determined the formulas to perform the calculations. We also determined the necessary variables. Now we can expand the algorithm given in the Problem Analysis and Algorithm Design section to solve the Student Grade problem given at the beginning of this programming example.

- 1. Declare the variables.
- 2. Create a `Scanner` object and associate it with the input source.
- 3. Create a `PrintWriter` object and associate it with the output source.
- 4. Get the student's first name and last name.
- 5. Output the student's first name and last name.
- 6. Read the five test scores.
- 7. Output the five test scores.
- 8. Find the average test score.
- 9. Output the average test score.
- 10. Close the files.

This program reads the data from a file and outputs the data to a file, so it must import the necessary classes from the packages `java.io` and `java.util`.

## COMPLETE PROGRAM LISTING

```java
//********************************************************
// Author D.S. Malik
//
// Program to calculate the average test score.
// Given a student's name and five test scores, this program
// calculates the average test score. The student's name, the
// five test scores, and the average test score is stored in the
// file testavg.out. The data is input from the file test.txt.
//********************************************************
import java.io.*;
import java.util.*;

public class StudentGrade
{
   public static void main(String[] args) throws
         FileNotFoundException
   {
      //declare and initialize the variables      //Step 1
      double test1, test2, test3, test4, test5;
      double average;
String firstName;
String lastName;
Scanner inFile =
       new Scanner(new FileReader("test.txt")); //Step 2
PrintWriter outFile = new
       PrintWriter("testavg.out"); //Step 3
firstName = inFile.next(); //Step 4
lastName = inFile.next(); //Step 4
outFile.println("Student Name: "
       + firstName + " " + lastName); //Step 5
//Step 6 - retrieve the five test scores
test1 = inFile.nextDouble();
test2 = inFile.nextDouble();
test3 = inFile.nextDouble();
test4 = inFile.nextDouble();
test5 = inFile.nextDouble();
outFile.printf("Test scores: %5.2f %5.2f %5.2f "
       + "%5.2f %5.2f %n", test1, test2,
       test3, test4, test5); //Step 7
average = (test1 + test2 + test3 + test4
       + test5) / 5.0; //Step 8
outFile.printf("Average test score: %5.2f %n",
       average); //Step 9
inFile.close(); //Step 10
outFile.close(); //Step 10
}
```

### Sample Run:

Input File (contents of the file test.txt):

Andrew Miller 87.50 89 65.75 37 98.50

Output File (contents of the file testavg.out):

Student Name: Andrew Miller

Test scores: 87.50 89.00 65.75 37.00 98.50

Average test score: 75.55

The preceding program uses five variables: test1, test2, test3, test4, and test5 to read the five test scores and then find the average test score. The Additional Student Files folder at www.ce.gagebrain.com contains a modified version of this program that uses only one variable, testscore, to read the test scores and another variable, sum, to find the sum of the test scores. The program is named StudentGradeVersion2.java.

## Debugging: Understanding Logic Errors and Debugging with print or println Statements

In the debugging section of Chapter 2, we illustrated how to understand and correct syntax errors. As we have seen, syntax errors are reported by the compiler, and the compiler not only reports syntax errors, it also gives some explanation about the errors. On the other hand, logic errors are typically not caught by the compiler except the trivial ones such as using a variable without properly initializing it. In this section, we illustrate how to spot and correct logic errors using print statements. Suppose that we want to write a program that takes as input the temperature in Fahrenheit and output the equivalent temperature in Celsius. The formula to convert the temperature is: Celsius = 5 / 9 * (Fahrenheit – 32). So consider the following program.

```java
import java.util.*;
public class LogicError1
{
   static Scanner console = new Scanner(System.in);
   public static void main(String[] args)
   {
      int fahrenheit;
      int celsius;
      System.out.print("Enter temperature in "
         + "Fahrenheit: ");
      fahrenheit = console.nextInt();
      System.out.println();
      celsius = 5 / 9 * (fahrenheit - 32);
      System.out.println(fahrenheit + " degree F = "
         + celsius + " degree C.");
   }
}
```

Sample Run 1: The user input is shaded.
Enter temperature in Fahrenheit: 32

32 degree F = 0 degree C.

Sample Run 2: The user input is shaded.
Enter temperature in Fahrenheit: 110

110 degree F = 0 degree C.

The result shown in the first calculation looks correct. However, the result in the second calculation is clearly not correct even though the same formula is used, because 110 degree F = 43 degree C. Thus, the value of celsius calculated in Line 10 is incorrect. Now the value of celsius is given by the expression 5 / 9 * (fahrenheit – 32). So we should look
