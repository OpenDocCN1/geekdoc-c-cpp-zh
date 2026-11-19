
Step 1. Prompt the user to enter the annual interest rate, the loan amount, and the number of years. (The interest rate is commonly expressed as a percentage of principal for a period of one year. This is known as the annual interest rate.)

Step 2. The input for the annual interest rate is a number in percent format, such as 4.5%. The program needs to convert it into a decimal by dividing it by 100. To obtain the monthly interest rate from the annual interest rate, divide it by 12, since a year has 12 months. To obtain the monthly interest rate in decimal format, you must divide the annual interest rate in percentage by 1200. For example, if the annual interest rate is 4.5%, then the monthly interest rate is 4.5/1200 = 0.00375.

Step 3. Compute the monthly payment using the preceding formula.

Step 4. Compute the total payment, which is the monthly payment multiplied by 12 and multiplied by the number of years.

Step 5. Display the monthly payment and total payment.

## Stage 4: Implementation

Implementation is also known as coding (writing the code). In the formula, you have to compute (1 + monthlyInterestRate)^(numberOfYears * 12), which can be obtained using pow(1 + monthlyInterestRate, numberOfYears * 12).

### LISTING 2.11 ComputeLoan.cpp

```cpp
#include <iostream>
#include <cmath>
using namespace std;

int main()
{
    // Enter yearly interest rate
    cout << "Enter yearly interest rate, for example 8.25: ";
    double annualInterestRate;
    cin >> annualInterestRate;

    // Obtain monthly interest rate
    double monthlyInterestRate = annualInterestRate / 1200;

    // Enter number of years
    cout << "Enter number of years as an integer, for example 5: ";
    int numberOfYears;
    cin >> numberOfYears;

    // Enter loan amount
    cout << "Enter loan amount, for example 120000.95: ";
    double loanAmount;
    cin >> loanAmount;

    // Calculate payment
    double monthlyPayment = loanAmount * monthlyInterestRate /
        (1 - 1 / pow(1 + monthlyInterestRate, numberOfYears * 12));
    double totalPayment = monthlyPayment * numberOfYears * 12;

    monthlyPayment = static_cast<int>(monthlyPayment * 100) / 100.0;
    totalPayment = static_cast<int>(totalPayment * 100) / 100.0;

    // Display results
    cout << "The monthly payment is " << monthlyPayment << endl <<
        "The total payment is " << totalPayment << endl;

    return 0;
}
```

![](img/ee1edca5e149dc7b6a059a942086b278_82_0.png)

| Variables | Line# | 10 | 13 | 18 | 23 | 26 | 28 | 30 | 31 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| annualInterestRate | 3 | | | | | | | | |
| monthlyInterestRate | | 0.0025 | | | | | | | |
| numberOfYears | | | 5 | | | | | | |
| loanAmount | | | | 1000 | | | | | |
| monthlyPayment | | | | | 17.9687 | | | | |
| totalPayment | | | | | | 1078.12 | | | |
| monthlyPayment | | | | | | | 17.96 | | |
| totalPayment | | | | | | | | 1078.12 | |

To use the pow(a, b) function, you have to include the cmath library in the program (line 2) in the same way you include the iostream library (line 1). The program prompts the user to enter annualInterestRate, numberOfYears, and loanAmount in lines 7-23. If you entered an input other than a numeric value, a runtime error would occur. Choose the most appropriate data type for the variable. For example, numberOfYears is better declared as int (line 17), although it could be declared as long, float, or double. Note that unsigned short might be the most appropriate for numberOfYears. For simplicity, however, the examples in this book will use int for integer and double for floating-point values. The formula for computing the monthly payment is translated into C++ code in lines 26-27. Line 28 obtains the total payment. Casting is used in lines 30-31 to obtain a new monthlyPayment and totalPayment with two digits after the decimal points.

## Stage 5: Testing

After the program is implemented, test it with some sample input data and verify whether the output is correct. Some of the problems may involve many cases, as you will see in later chapters. For these types of problems, you need to design test data that cover all cases.

**Tip** The system design phase in this example identified several steps. It is a good approach to code and test these steps incrementally by adding them one at a time. This approach makes it much easier to pinpoint problems and debug the program.

### 2.30 How would you write the following arithmetic expression?

\(\frac{-b + \sqrt{b^2 - 4ac}}{2a}\)

## 2.15 Case Study: Counting Monetary Units

*This section presents a program that breaks a large amount of money into smaller units.*

Suppose you want to develop a program that changes a given amount of money into smaller monetary units. The program lets the user enter an amount as a **double** value representing a total in dollars and cents, and outputs a report listing the monetary equivalent in the maximum number of dollars, quarters, dimes, nickels, and pennies, in this order, to result in the *minimum number of coins*, as shown in the sample run.

Here are the steps in developing the program:

- 1. Prompt the user to enter the amount as a decimal number, such as 11.56.
- 2. Convert the amount (e.g., 11.56) into cents (1156).
- 3. Divide the cents by 100 to find the number of dollars. Obtain the remaining cents using the cents remainder 100.
- 4. Divide the remaining cents by 25 to find the number of quarters. Obtain the remaining cents using the remaining cents remainder 25.
- 5. Divide the remaining cents by 10 to find the number of dimes. Obtain the remaining cents using the remaining cents remainder 10.
- 6. Divide the remaining cents by 5 to find the number of nickels. Obtain the remaining cents using the remaining cents remainder 5.
- 7. The remaining cents are the pennies.
- 8. Display the result.

The complete program is given in Listing 2.12.

### LISTING 2.12 ComputeChange.cpp

```cpp
#include <iostream>

using namespace std;

int main()
{
   // Receive the amount
   cout << "Enter an amount in double, for example 11.56: ";
   double amount;
   cin >> amount;

   int remainingAmount = static_cast<int>(amount * 100);

   // Find the number of one dollars
   int numberOfOneDollars = remainingAmount / 100;
   remainingAmount = remainingAmount % 100;
   // Find the number of quarters in the remaining amount
   int numberOfQuarters = remainingAmount / 25;
   remainingAmount = remainingAmount % 25;
   // Find the number of dimes in the remaining amount
   int numberOfDimes = remainingAmount / 10;
   remainingAmount = remainingAmount % 10;
   // Find the number of nickels in the remaining amount
   int numberOfNickels = remainingAmount / 5;
   remainingAmount = remainingAmount % 5;
   // Find the number of pennies in the remaining amount
   int numberOfPennies = remainingAmount;
   // Display results
   cout << "Your amount " << amount << " consists of " << endl
        << "\t" << numberOfOneDollars << " dollars" << endl
        << "\t" << numberOfQuarters << " quarters" << endl
        << "\t" << numberOfDimes << " dimes" << endl
        << "\t" << numberOfNickels << " nickels" << endl
        << "\t" << numberOfPennies << " pennies" << endl;
   return 0;
}
```

Enter an amount in double, for example 11.56: 11.56 [Enter]
Your amount 11.56 consists of
11 dollars
2 quarters
0 dimes
1 nickels
1 pennies

| Variables | Line# | 9 | 11 | 14 | 15 | 18 | 19 | 22 | 23 | 26 | 27 | 30 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| amount | | 11.56 | | | | | | | | | | |
| remainingAmount | | | 1156 | 56 | | 6 | | 6 | | | 1 | |
| numberOfOneDollars | | | | 11 | | | | | | | | |
| numberOfQuarters | | | | | | 2 | | | | | | |
| numberOfDimes | | | | | | | | 0 | | | | |
| numberOfNickels | | | | | | | | | | 1 | | |
| numberOfPennies | | | | | | | | | | | | 1 |

The variable `amount` stores the amount entered from the keyboard (lines 7-9). This variable should not be changed, because the amount has to be used at the end of the program to display the results. The program introduces the variable `remainingAmount` (line 11) to store the changing `remainingAmount`.
