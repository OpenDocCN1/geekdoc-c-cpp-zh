
the program includes the declarations listed in Steps 2 and 3, the statements for closing the files are:

```
inData.close();
outData.close();
```

> On some systems, it is not necessary to close the files. When the program terminates, the files are closed automatically. Nevertheless, it is a good practice to close the files yourself. Also, if you want to use the same file stream variable to open another file, you must close the first file opened with that file stream variable.

In skeleton form, a program that uses file I/O usually takes the following form:

```
#include <fstream>
//Add additional header files you use
using namespace std;
int main()
{
    //Declare file stream variables such as the following
    ifstream inData;
    ofstream outData;
    .
    .
    .
    //Open the files      //open the input file
    inData.open("prog.dat"); //open the input file
    outData.open("prog.out"); //open the output file
    //Code for data manipulation
    //Close files
    inData.close();
    outData.close();
    return 0;
}
```

Recall that Step 3 requires the file to be opened for file I/O. Opening a file associates a file stream variable declared in the program with a physical file at the source, such as a disk. In the case of an input file, the file must exist before the open statement executes. If the file does not exist, the open statement fails and the input stream enters the fail state. An output file does not have to exist before it is opened; if the output file does not exist, the computer prepares an empty file for output. If the designated output file already exists, by default, the old contents are erased when the file is opened.

NOTE To add the output at the end of an existing file, you can use the option ios::app as follows. Suppose that outData is declared as before and you want to add the output at the end of the existing file, say, firstProg.out. The statement to open this file is:
outData.open("firstProg.out", ios::app);
If the file firstProg.out does not exist, then the system creates an empty file.

NOTE Appendix E discusses binary and random access files.

## PROGRAMMING EXAMPLE: Movie Tickets Sale and Donation to Charity

A movie in a local theater is in great demand. To help a local charity, the theater owner has decided to donate to the charity a portion of the gross amount generated from the movie. This example designs and implements a program that prompts the user to input the movie name, adult ticket price, child ticket price, number of adult tickets sold, number of child tickets sold, and percentage of the gross amount to be donated to the charity. The output of the program is as follows.

![](img/aa84ba351d82a9d82a66bc1df372151c_214_0.png)

```
**************************************************
Movie Name: .................... Journey to Mars
Number of Tickets Sold: ............ 2650
Gross Amount: .................... $ 9150.00
Percentage of Gross Amount Donated: ... 10.00%
Amount Donated: .................... $ 915.00
Net Sale: ............................ $ 8235.00
```

Note that the strings, such as "Movie Name:", in the first column are left-justified, the numbers in the right column are right-justified, and the decimal numbers are output with two decimal places.

- **Input** The input to the program consists of the movie name, adult ticket price, child ticket price, number of adult tickets sold, number of child tickets sold, and percentage of the gross amount to be donated to the charity.
- **Output** The output is as shown above.

To calculate the amount donated to the local charity and the net sale, you first need to determine the gross amount. To calculate the gross amount, you multiply the number of adult tickets sold by the price of an adult ticket, multiply the number of child tickets sold by the price of a child ticket, and then add these two numbers. That is:

```
grossAmount = adultTicketPrice * noOfAdultTicketsSold
+ childTicketPrice * noOfChildTicketsSold;
```

Next, you determine the percentage of the amount donated to the charity and then calculate the net sale amount by subtracting the amount donated from the gross amount. The formulas to calculate the amount donated and the net sale amount are given below. This analysis leads to the following algorithm:

1. Get the movie name.
2. Get the price of an adult ticket.
3. Get the price of a child ticket.
4. Get the number of adult tickets sold.
5. Get the number of child tickets sold.
6. Get the percentage of the gross amount donated to the charity.
7. Calculate the gross amount using the following formula:
   `grossAmount = adultTicketPrice * noOfAdultTicketsSold + childTicketPrice * noOfChildTicketsSold;`
8. Calculate the amount donated to the charity using the following formula:
   `amountDonated = grossAmount * percentDonation / 100;`
9. Calculate the net sale amount using the following formula:
   `netSaleAmount = grossAmount - amountDonated;`

## Variables

From the preceding discussion, it follows that you need variables to store the movie name, adult ticket price, child ticket price, number of adult tickets sold, number of child tickets sold, percentage of the gross amount donated to the charity, gross amount, amount donated, and net sale amount. Therefore, the following variables are needed:

```
string movieName;
double adultTicketPrice;
double childTicketPrice;
int noOfAdultTicketsSold;
int noOfChildTicketsSold;
double percentDonation;
double grossAmount;
double amountDonated;
double netSaleAmount;
```

Because movieName is declared as a string variable, you need to include the header file string. Therefore, the program needs, among others, the following include statement:

```
#include <string>
```

In the output, the first column is left-justified and the numbers in the second column are right-justified. Therefore, when printing a value in the first column, the manipulator left is used; before printing a value in the second column, the manipulator right is used. The empty space between the first and second columns is filled with dots; the program uses the manipulator setfill to accomplish this goal. In the lines showing the gross amount, amount donated, and net sale amount, the space between the $ sign and the number is filled with blank spaces. Therefore, before printing the dollar sign, the program uses the manipulator setfill to set the filling character to blank. The following statements accomplish the desired output:

```
cout << "************" << endl;
cout << "************" << endl;
cout << setfill('.') << left << setw(35) << " Movie Name: "
<< right << setw(35) << movieName << endl;
cout << left << setw(35) << " Number of Tickets Sold: "
<< setfill(' ') << right << setw(10)
<< noOfAdultTicketsSold + noOfChildTicketsSold
<< endl;
cout << setfill('.') << left << setw(35) << " Gross Amount: "
<< setfill(' ') << right << setw(8) << "$"
<< setw(8) << grossAmount << endl;
cout << setfill('.') << left << setw(35)
<< " Percentage of Gross Amount Donated: "
<< setw(9) << percentDonation << "%" << endl;
cout << setfill('.') << left << setw(35)
<< " Amount Donated: " << right << setw(8)
<< "$" << setw(8) << amountDonated << endl;
cout << setfill('.') << left << setw(35) << " Net Sale: "
<< setfill(' ') << right << setw(8) << "$"
<< setw(8) << netSaleAmount << endl;
```

In the preceding sections, we analyzed the problem and determined the formulas to do the calculations. We also determined the necessary variables and named constants. We can now expand the previous algorithm to solve the problem given at the beginning of this programming example.

1. Declare the variables.
2. Set the output of the floating-point numbers to two decimal places in a fixed decimal format with a decimal point and trailing zeros. Include the header file iomanip.
3. Prompt the user to enter a movie name.
4. Input (read) the movie name. Because the name of a movie might contain more than one word (and, therefore, might contain blanks), the program uses the function getline to input the movie name.
5. Prompt the user to enter the price of an adult ticket.
6. Input (read) the price of an adult ticket.
7. Prompt the user to enter the price of a child ticket.
8. Input (read) the price of a child ticket.
9. Prompt the user to enter the number of adult tickets sold.
10. Input (read) the number of adult tickets sold.
11. Prompt the user to enter the number of child tickets sold.
12. Input (read) the number of child tickets sold.
13. Prompt the user to enter the percentage of the gross amount donated.
14. Input (read) the percentage of the gross amount donated.
15. Calculate the gross amount.
16. Calculate the amount donated.
17. Calculate the net sale amount.
18. Output the results.

## COMPLETE PROGRAM LISTING

```
//**********************************************************************
// Author: D.S. Malik
//
// Program: Movie Tickets Sale
// This program determines the money to be donated to a
// charity. It prompts the user to input the movie name, adult
// ticket price, child ticket price, number of adult tickets
// sold, number of child tickets sold, and percentage of the
// gross amount to be donated to the charity.
//**********************************************************************

#include <iostream>
#include <iomanip>
#include <string>

using namespace std;

int main()
{
   //Step 1
   string movieName;
   double adultTicketPrice;
```
