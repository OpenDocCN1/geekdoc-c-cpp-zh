
mark-up, the store's selling price of the item, the sales tax rate, the sales tax, and the final price of the item. (The final price of the item is the selling price plus the final sales tax.)

- 14. **(Hard drive storage capacity)** If you buy a 40GB hard drive, then chances are that the actual storage on the hard drive is not 40GB. This is due to the fact that, typically, a manufacturer uses 1000 bytes as the value of 1K bytes, 1000K bytes as the value of 1MB, 1000MB as the value of 1GB. Therefore, a 40GB byte hard drive contains 40,000,000,000 bytes. However, in computer memory, as given in Table 1-1 (Chapter 1), 1KB is equal to 1024 bytes, and so on. So the actual storage on a 40GB hard drive is approximately 37.25GB. (You might like to read the fine print next time you buy a hard drive.) Write a program that prompts the user to enter the size of the hard drive specified by the manufacturer, on the hard drive box, and outputs the actual storage capacity of the hard drive.

- 15. Write a program to implement and test the algorithm that you designed for Exercise 17 of Chapter 1. (You may assume that the value of π = 3.141593. In your program, declare a named constant to store this value.)

- 16. A milk carton can hold 3.78 liters of milk. Each morning, a dairy farm ships cartons of milk to a local grocery store. The cost of producing one liter of milk is $0.38, and the profit of each carton of milk is $0.27. Write a program that does the following:
- a. Prompts the user to enter the total amount of milk produced in the morning.
- b. Outputs the number of milk cartons needed to hold milk. (Round your answer to the nearest integer).
- c. Outputs the cost of producing milk.
- d. Outputs the profit for producing milk.

- 17. Redo Programming Exercise 16 so that the user can also input the cost of producing one liter of milk and the profit on each carton of milk.

- 18. You found an exciting summer job for five weeks. It pays, say, $15.50 per hour. Suppose that the total tax you pay on your summer job income is 14%. After paying the taxes, you spend 10% of your net income to buy new clothes and other accessories for the next school year and 1% to buy school supplies. After buying clothes and school supplies, you use 25% of the remaining money to buy savings bonds. For each dollar you spend to buy savings bonds, your parents spend $0.50 to buy additional savings bonds for you. Write a program that prompts the user to enter the pay rate for an hour and the number of hours you worked each week. The program then outputs the following:
- a. Your income before and after taxes from your summer job.
- b. The money you spend on clothes and other accessories.
- c. The money you spend on school supplies.
- d. The money you spend to buy savings bonds.
- e. The money your parents spend to buy additional savings bonds for you.

- 19. Write a program that prompts the user to input a number of quarters, dimes, and nickels. The program then outputs the total value of the coins in pennies.

- 20. Newton's law states that the force, F, between two bodies of masses M1 and M2 is given by: F = k(M1 M2 / d^2), in which k is the gravitational constant and d is the distance between the bodies. The value of k is approximately 6.67 x 10^-8 dyn. cm^2/g^2. Write a program that prompts the user to input the masses of the bodies and the distance between the bodies. The program then outputs the force between the bodies.

- 21. One metric ton is approximately 2205 pounds. Write a program that prompts the user to input the amount of rice, in pounds, a bag can hold. The program outputs the number of bags needed to store one metric ton of rice.

- 22. Cindy uses the services of a brokerage firm to buy and sell stocks. The firm charges 1.5% service charges on the total amount for each transaction, buy or sell. When Cindy sells stocks, she would like to know if she gained or lost on a particular investment. Write a program that allows Cindy to input the number of shares sold, the purchase price of each share, and the selling price of each share. The program outputs the amount invested, the total service charges, amount gained or lost, and the amount received after selling the stock.

- 23. A piece of wire is to be bent in the form of a rectangle to put around a picture frame. The length of the picture frame is 1.5 times the width. Write a program that prompts the user to input the length of the wire and outputs the length and width of the picture frame.

- 24. Repeat Exercise 23, but the wire is to be bent in the form of a circle. In this case, the user specifies the length of the wire and the program outputs the radius and area of the circle. (You may assume that pi = 3.1416. Also declare it as a named constant.)

- 25. A room has one door, two windows, and a built-in bookshelf and it needs to be painted. Suppose that one gallon of paint can paint 120 square feet. Write the program that prompts the user to input the lengths and widths of the door, each window, the bookshelf, and the length, width, and height of the room (in feet). The program outputs the amount of paint needed to paint the walls of the room.

- 26. Modify Exercise 25 so that the user can also specify the area that can be painted with one gallon of paint.

- 27. In an elementary school, a mixture of equal amounts of nuts and dried fruit is provided during lunch. Suppose that the number of calories in each pound of nuts is 0.70 times the number of calories in each pound of dried fruit. Write a program that prompts the user to input the number of students in the elementary school, the number of calories required for each student from the mixture, and the number of calories in each pound of nuts. The program outputs the amount of nuts and dried fruit needed for the students. (For simplicity, assume that each student requires the same amount of calories.)

## INPUT/OUTPUT

IN THIS CHAPTER, YOU WILL:

- 1. Learn what a stream is and examine standard input and output streams
- 2. Explore how to read data from the standard input device
- 3. Learn how to use predefined functions in a program
- 4. Explore how to use the input stream functions get, ignore, putback, and peek
- 5. Become familiar with input failure
- 6. Learn how to write data to the standard output device
- 7. Discover how to use manipulators in a program to format output
- 8. Learn how to perform input and output operations with the string data type
- 9. Learn how to debug logic errors
- 10. Become familiar with file input and output

In Chapter 2, you were introduced to some of C++’s input/output (I/O) instructions, which get data into a program and print the results on the screen. You used cin and the extraction operator >> to get data from the keyboard, and cout and the insertion operator << to send output to the screen. Because I/O operations are fundamental to any programming language, in this chapter, you will learn about C++’s I/O operations in more detail. First, you will learn about statements that extract input from the standard input device and send output to the standard output device. You will then learn how to format output using manipulators. In addition, you will learn about the limitations of the I/O operations associated with the standard input/output devices and learn how to extend these operations to other devices.

## I/O Streams and Standard I/O Devices

A program performs three basic operations: it gets data, it manipulates the data, and it outputs the results. In Chapter 2, you learned how to manipulate numeric data using arithmetic operations. In later chapters, you will learn how to manipulate nonnumeric data. Because writing programs for I/O is quite complex, C++ offers extensive support for I/O operations by providing substantial prewritten I/O operations, some of which you encountered in Chapter 2. In this chapter, you will learn about various I/O operations that can greatly enhance the flexibility of your programs.

In C++, I/O is a sequence of bytes, called a stream, from the source to the destination. The bytes are usually characters, unless the program requires other types of information, such as a graphic image or digital speech. Therefore, a **stream** is a sequence of characters from the source to the destination. There are two types of streams:

**Input stream:** A sequence of characters from an input device to the computer.

**Output stream:** A sequence of characters from the computer to an output device.

Recall that the standard input device is usually the keyboard, and the standard output device is usually the screen. To receive data from the keyboard and send output to the screen, every C++ program must use the header file iostream. This header file contains, among other things, the definitions of two data types, istream (input stream) and ostream (output stream). The header file also contains two variable declarations, one for cin (pronounced “see-in”), which stands for common input, and one for cout (pronounced “see-out”), which stands for common output.

These variable declarations are similar to the following C++ statements:

```
istream cin;
ostream cout;
```

To use cin and cout, every C++ program must use the preprocessor directive:

```
#include <iostream>
```
