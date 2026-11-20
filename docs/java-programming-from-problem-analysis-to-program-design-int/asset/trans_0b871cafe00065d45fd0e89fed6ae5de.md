

### 8. Consider the following statements:

```
String str = "Going to the amusement park";
char ch;
int len;
int position;
```

- a. What value is stored in ch by the following statement?
  ch = str.charAt(0);
- b. What value is stored in ch by the following statement?
  ch = str.charAt(10);
- c. What value is stored in len by the following statement?
  len = str.length();
- d. What value is stored in position by the following statement?
  position = str.indexOf('t');
- e. What value is stored in position by the following statement?
  position = str.indexOf("park");

### 9. Assume the declaration in Exercise 8. What is the output of the following statements?

- a. System.out.println(str.substring(0, 5));
- b. System.out.println(str.substring(13, 22));
- c. System.out.println(str.toUpperCase());
- d. System.out.println(str.toLowerCase());
- e. System.out.println(str.replace('t', '*'));

### 10. Suppose that you have the following statements:

```
String str;
str = "Java programming: from problem analysis to program design";
```

What is the value of the following expressions?

- a. str.indexOf("analysis")
- b. str.substring(5, 16)
- c. str.startsWith("Java")
- d. str.startsWith("J")
- e. str.endsWith(".")

### 11. Suppose that you have the following statements:

```
String str;
String str1 = "programming";
str = "Java programming: from problem analysis to program design";
```

What is the value of the following expressions?

- a. `str.regionMatches(6, str1, 0, str1.length())`
- b. `str.regionMatches(true, 31, "Analysis", 0, 8)`

### 12. Which class contains the function pow? Write the statement to use the method pow to compute and output 6.5^3.5

### 13. Suppose that name is a variable of type String. Write the input statement to read and store the input Brenda Clinton in name. (Assume that the input is from the standard input device and it is the only input in a line; and console is a Scanner object initialized to the standard input device.)

### 14. a. What method is used to create an input dialog box?
- b. What method is used to create an output dialog box?
- c. What is the name of the class that contains the methods to create input and output dialog boxes?
- d. What is the name of the package that contains the class described in part c?

### 15. What does the following statement do? (Assume that scoreStr is a String variable.)

```
scoreStr = JOptionPane.showInputDialog("Enter the score:");
```

### 16. Write a Java statement that creates the output dialog box in Figure 3-16.

![](img/385f0ac1812333f7bf8ea10e955cbe13_206_0.png)

FIGURE 3-16 Figure for Exercise 16, Chapter 3

### 17. Write a Java statement that creates the output dialog box in Figure 3-17.

![](img/385f0ac1812333f7bf8ea10e955cbe13_206_1.png)

FIGURE 3-17 Figure for Exercise 17, Chapter 3

### 18. Consider the statements:

```
double x = 75.3987;
double y = 982.89764;
```

What is the output of the following statements?

- a. `System.out.printf("%2f \n", x);`
- b. `System.out.printf("%.2f \n", y);`
- c. `System.out.printf("%.3f \n", x);`
- d. `System.out.printf("%.3f \n", y);`

### 19. Consider the statements:

```
int x, y;
char ch;
```

and the input:

```
46 A 49
```

Write the Java statements that would store 46 into x, 'A' into ch, and 49 into y.

### 20. The following program is supposed to read two numbers from a file named Ex20Input.txt, and write the sum of the numbers to a file named Ex20Output.dat. However, it fails to do so. Rewrite the program so that it performs correctly. (You may assume that both numbers are on the same line.)

```
import java.util.*;
public class Ch3Ex20
{
   public static void main(String[] args)
   {
      Scanner inFile =
         new Scanner(new FileReader("Ex20Input.txt"));
      int num1, num2;
      num1 = inFile.nextInt();
      num2 = inFile.nextInt();
      outFile.println("Sum = " + (num1 + num2));
      outFile.close();
   }
}
```

### 21. Which package must be imported to use the class PrintWriter?

### 22. Suppose that infile is a Scanner object and employee.dat is a file that contains employees' information. Write the Java statement that opens this file using the variable infile.

### 23. Suppose that infile is a Scanner object associated with the file that contains the following data: 27306 savings 7503.35. Write the Java statements that read and store the first input in the int variable acctNumber, the second input in the String variable accountType, and the third input in the double variable balance.

### 24. Suppose that you have the following statements:

```
PrintWriter outfile;
double distance = 375;
double speed = 58;
double travelTime;
```

Write Java statements to do the following:

- a. Open the file travel.dat using the variable outfile.
- b. Write the values of the variables distance and speed, to two decimal places, in the file travel.dat.
- c. Calculate and write the travelTime, to two decimal places, in the file travel.dat.

### 25. A program reads data from a file called inputFile.dat and, after doing some calculations, writes the results to a file called outFile.dat. Answer the following questions:

- a. After the program executes, what are the contents of the file inputFile.dat?
- b. After the program executes, what are the contents of the file outFile.dat if this file was empty before the program executed?
- c. After the program executes, what are the contents of the file outFile.dat if this file contained 100 numbers before the program executed?
- d. What would happen if the file outFile.dat did not exist before the program executed?

## PROGRAMMING EXERCISES

### 1. Consider the following incomplete Java program:

```
public class Ch3_PrExercise1
{
public static void main(String[] args)
{
.
.
.
}
}
```

- a. Write Java statements that import the classes Scanner, FileReader, and PrintWriter from the packages java.util and java.io.
- b. Write statements that declare inFile to be a reference variable of type Scanner and outFile to be a reference variable of type PrintWriter.
- c. The program will read data from the file inData.txt and write output to the file outData.dat. Write statements to open both these files, associate inFile with inData.txt, and associate outFile with outData.dat.
- d. Suppose that the file inData.txt contains the following data:

```
10.20 5.35
15.6
Randy Gill 31
18500 3.5
A
```

The numbers in the first line represent the length and width, respectively, of a rectangle. The number in the second line represents the radius of a circle. The third line contains the first name, last name, and the age of a person. The first number in the fourth line is the savings account balance at the beginning of the month and the second number is the interest rate per year. (Assume that π = 3.1416.) The fifth line contains an uppercase letter between A and Y (inclusive). Write statements so that after the program executes, the contents of the file outData.txt are as shown below. If necessary, declare additional variables. Your statements should be general enough so that if the content of the input file changes and the program is run again (without editing and recompiling), it outputs the appropriate results.

```
Rectangle:
Length = 10.20, width = 5.35, area = 54.57, perimeter = 31.10
Circle:
Radius = 15.60, area = 764.54, circumference = 98.02
Name: Randy Gill, age: 31
Beginning balance = $18500.00, interest rate = 3.50
Balance at the end of the month = $18553.96
The character that comes after A in the ASCII set is B
```

- e. Write the statement that closes the output file.
- f. Write a Java application program that tests the Java statements that you wrote in parts a-e.

### 2. Consider the following program in which the statements are in the incorrect order. Rearrange the statements so that the program prompts the user to input the height and the radius of the base of a cylinder, and outputs the volume and surface area of the cylinder. Also modify the relevant output statements to format the output to two decimal places.

