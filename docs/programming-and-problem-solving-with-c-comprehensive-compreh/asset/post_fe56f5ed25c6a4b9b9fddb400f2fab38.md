
| Item | Usage |
|---|---|
| Argument | Appears in a function call. The corresponding parameter may be either a reference parameter or a value parameter. |
| Value parameter | Appears in a function heading. Receives a copy of the value of the corresponding argument, which will be coerced if necessary. |
| Reference parameter | Appears in a function heading. Receives the address of the corresponding argument. Its corresponding type must have an ampersand (&) appended to it. The type of an argument must exactly match the type of the parameter. |

## SOFTWARE MAINTENANCE CASE STUDY: Refactoring a Program

**MAINTENANCE TASK:** For the Problem-Solving Case Study in Chapter 3, we wrote a mortgage payment calculator. In the Software Maintenance Case Study in Chapter 4, we changed it to use file I/O. In Chapter 5, we revised the input to allow interest to be entered either as a decimal or as a percentage. In Chapter 6, we expanded the program’s capabilities, including calculation of the total interest paid over the period of the loan, and allowing entry of data for multiple loans in one run. Needless to say, by now this program has gotten quite long and complicated. It’s time to refactor it.

When the goal of a maintenance project is to improve the maintainability of a program without changing its functionality, the process is called **refactoring**. Because this program has been changed so often, let’s start over with a problem statement and a functional decomposition. In a refactoring situation, however, our functional decomposition is done in light of the known solution to the problem. In many cases, the process involves arranging existing statements into encapsulated functions so that the code is easier to understand and to modify.

**Refactoring** Modifying code to improve its quality without changing its functionality.

**PROBLEM STATEMENT:** Write a program that calculates the monthly payment for a loan, given the loan amount, the length of the loan in years, and the interest rate either in decimal or percentage form. The input values, the monthly payment, and the total interest paid should be printed on the standard input device.

The loop that we added was based on a loan payment: A negative loan payment ended the processing. We do the same here. The main module can be written from this problem statement with no further discussion.

### Main

```
Get loan amount
WHILE loan amount is greater than zero
    Get rest of input (interest and number of years)
    Set numberOfPayments to numberOfYears * 12
    Determine payment
    Set totalInterest to payment * numberOfPayments - loanAmount
    Print results
    Get loan amount
```

### GetLoanAmt(Out: loanAmount)

In the original design, we printed all the prompts together, and printed them all again at the end of the loop. A better design is to separate the prompt for the loan amount from the prompts for the other values, and to issue each kind of prompt just before the respective value is to be read.

```
Print "Input loan amount. A negative loan amount ends the processing."
Read loanAmount
```

### GetRest(Out: monthlyInterest, numberOfYears)

```
Get monthlyInterest
Get Years
```

### GetInterest(Out: monthlyInterest)

Remember that the yearly interest can be entered either as a percentage or as a decimal value. The GetInterest module can decide which form was used for input and send the appropriate value back to the calling module.

```
Print "Input interest rate. An interest rate of less than 0.25 is assumed to be "
       "a decimal rather than a percentage."
Read yearlyInterest
IF (yearlyInterest greater than or equal to 0.25)
    Set yearlyInterest to yearlyInterest / 100
Set monthlyInterest to yearlyInterest / 12
```

### GetYears(Out: numberOfYears) Level 2

```
Print "Enter number of years of the loan."
Read numberOfYears
```

### DeterminePayment(Out: payment; In: loanAmount, monthlyInterest, numberOfPayments) Level 1

```
Set payment to (loanAmount * pow(1 + monthlyInterest, numberOfPayments)
       * monthlyInterest)/(pow(1 + monthlyInterest, numberOfPayments) - 1);
```

### PrintResults(In: loanAmount, yearlyInterest, numberOfPayments, payment, totalInterest) Level 1

In the original versions, we computed the total amount of interest in the output statement because the calculation was an add-on feature. Here we have put it where it belongs in the main module. However, we leave the conversion of the interest rate to a percentage as part of the output.

```
Print "Loan amount:" loanAmount
Print "Interest rate:" yearlyInterest * 100, "%"
Print "Number of payments:" numberOfPayments
Print "Monthly payments:" payment
Print "Total interest:" totalInterest
```

There are several things to note about this decomposition. First, issuing the prompts when they are needed keeps us from repeating an extra request for the interest rate and length of the loan. Second, one module—GetLoanAmt—is called from two different places in the design. Third, module PrintResults has no formatting information. At the design stage, we can specify what the output should look like, but not how the formatting is done, which is specific to the C++ implementation. If there are specific formatting requirements, they would appear in the problem statement.

### MODULE STRUCTURE CHART

![](img/bd41361c8cd4e736eeb035c1237fbe0f_503_0.png)

This looks like a very complicated design for such a simple problem. Do we really need to represent each module as a C++ function? The answer depends on your programming style. Some modules definitely should be functions—for example, PrintResults. Other modules probably should not be functions—for example, GetYears. Whether to implement the remaining modules as functions is up to the programmer. As we stated earlier, the key question is whether using a function makes the program easier to understand. “Easier to understand” is open to individual interpretation. Here, we choose to turn all the modules except GetYears into functions. Although GetLoanAmt is only two lines long, it is called from two places and, therefore, should be a function. Module DeterminePayment is only one statement long, but it is a complicated statement. It is appropriate to push the formula to a lower level. The reader does not need to know how the payment amount is calculated.

The first step is to create the function prototypes, being sure that all Out and In/out parameters have ampersands attached to the respective data types. Notice that we include the parameter names in the prototypes because our use of meaningful identifiers helps to automatically document what each parameter does.

```
void GetLoanAmt(float& loanAmount)
void GetRest(float& monthlyInterest, int& numberOfYears)
void GetInterest(float& monthlyInterest)
void DeterminePayment(float& loanAmount, int yearlyInterest,
                     int numberOfPayments, float& payment)
```

We have suggested documenting modules with a descriptive comment beside each parameter, and marking the direction of flow. We do show the direction of flow on each module parameter, but it is necessary to document (comment) a parameter only when the name isn't self-explanatory.

In C++, the absence of an ampersand on the type indicates that its direction of flow is In. If the parameter has an ampersand, it is either an Out or an In/out parameter. Out is more common, so we do not explicitly document this case. When the value is both used and changed, then adding a comment identifying it as In/out would be useful. There is no such example in this problem.

```
// ********** Calculator program
// Loan Calculator program
// This program determines the monthly payments on a loan given
// the loan amount, the yearly interest rate, number of years,
// and total interest paid over the period of the loan.
// The process repeats until a negative loan amount is entered.
// ****************************************************************
#include <cmath>
#include <iomanip>
#include <iostream>
using namespace std;

// Function prototypes
void GetLoanAmt(float& loanAmount);
void GetRest(float& monthlyInterest, int& numberOfYears);
void GetInterest(float& monthlyInterest);
void DeterminePayment(float loanAmount, float monthlyInterest,
    int numberOfPayments, float& payment);
void PrintResults(float loanAmount, float yearlyInterest,
    int numberOfPayments, float payment,
    float totalInterest);

int main()
{
    // Variable declarations
    float loanAmount;
    int numberOfYears;
    float monthlyInterest;
    int numberOfPayments;
    float payment;
    float totalInterest;

    // Calculate payments
    GetLoanAmt(loanAmount);
    while (loanAmount > 0)
    {
    GetRest(monthlyInterest, numberOfYears);
    numberOfPayments = numberOfYears * 12;
```
