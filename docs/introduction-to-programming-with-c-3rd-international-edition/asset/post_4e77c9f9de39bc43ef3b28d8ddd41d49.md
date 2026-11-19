
## 3.8 Case Study: Computing Taxes

You can use nested if statements to write a program for computing taxes.

The United States federal personal income tax is calculated based on filing status and taxable income. There are four filing statuses: single filers, married filing jointly or qualified widow(er), married filing separately, and head of household. The tax rates vary every year. Table 3.2 shows the rates for 2009. If you are, say, single with a taxable income of $10,000, the first $8,350 is taxed at 10% and the other $1,650 is taxed at 15%, so, your total tax is $1,082.50.

| Marginal Tax Rate | Single | Married Filing Jointly or Qualifying Widow(er) | Married Filing Separately | Head of Household |
| :--- | :--- | :--- | :--- | :--- |
| 10% | $0 – $8,350 | $0 – $16,700 | $0 – $8,350 | $0 – $11,950 |
| 15% | $8,351 – $33,950 | $16,701 – $67,900 | $8,351 – $33,950 | $11,951 – $45,500 |
| 25% | $33,951 – $82,250 | $67,901 – $137,050 | $33,951 – $68,525 | $45,501 – $117,450 |
| 28% | $82,251 – $171,550 | $137,051 – $208,850 | $68,526 – $104,425 | $117,451 – $190,200 |
| 33% | $171,551 – $372,950 | $208,851 – $372,950 | $104,426 – $186,475 | $190,201 – $372,950 |
| 35% | $372,951+ | $372,951+ | $186,476+ | $372,951+ |

You are to write a program to compute personal income tax. Your program should prompt the user to enter the filing status and taxable income and compute the tax. Enter 0 for single filers, 1 for married filing jointly or qualified widow(er), 2 for married filing separately, and 3 for head of household.

Your program computes the tax for the taxable income based on the filing status. The filing status can be determined using if statements outlined as follows:

```
if (status == 0)
{
   // Compute tax for single filers
}
else if (status == 1)
{
   // Compute tax for married filing jointly or qualified widow(er)
}
else if (status == 2)
{
   // Compute tax for married filing separately
}
else if (status == 3)
{
   // Compute tax for head of household
}
else
{
   // Display wrong status
}
```

For each filing status there are six tax rates. Each rate is applied to a certain amount of taxable income. For example, of a taxable income of $400,000 for single filers, $8,350 is taxed at 10%, (33,950 – 8,350) at 15%, (82,250 – 33,950) at 25%, (171,550 – 82,250) at 28%, (372,950 – 171,550) at 33%, and (400,000 – 372,950) at 35%.

Listing 3.3 gives the solution to compute taxes for single filers. The complete solution is left as an exercise.

### LISTING 3.3 ComputeTax.cpp

```
#include <iostream>

#include <iomanip>
using namespace std;

int main()
{
    // Prompt the user to enter filing status
    cout << "(0-single filer, 1-married jointly, "
         << "or qualifying widow(er), " << endl
         << "2-married separately, 3-head of household)" << endl
         << "Enter the filing status: ";

    int status;
    cin >> status; // input status

    // Prompt the user to enter taxable income
    cout << "Enter the taxable income: ";
    double income;
    cin >> income; // input income

    // Compute tax
    double tax = 0; // compute tax

    if (status == 0) // Compute tax for single filers
    {
        if (income < 8350)
            tax = income * 0.10;
        else if (income < 33950)
            tax = 8350 * 0.10 + (income - 8350) * 0.15;
        else if (income < 82250)
            tax = 8350 * 0.10 + (33950 - 8350) * 0.15 +
                (income - 33950) * 0.25;
        else if (income < 171550)
            tax = 8350 * 0.10 + (33950 - 8350) * 0.15 +
                (82250 - 33950) * 0.25 + (income - 82250) * 0.28;
        else if (income < 372950)
            tax = 8350 * 0.10 + (33950 - 8350) * 0.15 +
                (82250 - 33950) * 0.25 + (171550 - 82250) * 0.28 +
                (income - 171550) * 0.33;
        else
            tax = 8350 * 0.10 + (33950 - 8350) * 0.15 +
                (82250 - 33950) * 0.25 + (171550 - 82250) * 0.28 +
                (372950 - 171550) * 0.33 + (income - 372950) * 0.35;
    }

    else if (status == 1) // Compute tax for married filing jointly
    {
        // Left as an exercise
    }

    else if (status == 2) // Compute tax for married separately
    {
        // Left as an exercise
    }
    else if (status == 3) // Compute tax for head of household
    {
       // Left as an exercise
    }
    else
    {
       cout << "Error: invalid status";
       return 0;
    }
    // Display the result
    cout << "Tax is " << static_cast<int>(tax * 100) / 100.0 << endl;
    return 0;
}
```

![](img/ee1edca5e149dc7b6a059a942086b278_112_0.png)

| Line# | status | income | tax | Output |
|---|---|---|---|---|
| 13 | 0 | | | |
| 18 | | 400000 | | |
| 21 | | | 0 | |
| 40 | | | 130599 | |
| 63 | | | | Tax is 130599 |

The program receives the filing status and taxable income. The multi-way if-else statements (lines 23, 44, 48, 52, 56) check the filing status and compute the tax on which it is based.

To test a program, you should provide the input that covers all cases. For this program, your input should cover all statuses (0, 1, 2, 3). For each status, test the tax for each of the six brackets. So, there are a total of 24 cases.

> for all programs, you should write a small amount of code and test it before adding more code. This is called incremental development and testing. This approach makes identifying errors easier, because the errors are likely in the new code you just added.

## 3.17 Are the following statements equivalent?

```
if (income <= 10000)
tax = income * 0.1;
else if (income <= 20000)
tax = 1000 +
(income - 10000) * 0.15;
```

```
if (income <= 10000)
tax = income * 0.1;
else if (income > 10000 &&
income <= 20000)
tax = 1000 +
(income - 10000) * 0.15;
```

## 3.9 Generating Random Numbers

You can use the `rand()` function to obtain a random integer.

Suppose you want to develop a program for a first-grader to practice subtraction. The program randomly generates two single-digit integers, number1 and number2, with number1 >= number2, and it displays to the student a question such as “What is 9 – 2?” After the student enters the answer, the program displays a message indicating whether it is correct.

To generate a random number, use the `rand()` function in the `cstdlib` header file. This function returns a random integer between 0 and `RAND_MAX`. `RAND_MAX` is platform-dependent constant. In Visual C++, `RAND_MAX` is 32767.

The numbers `rand()` produces are pseudorandom. That is, every time it is executed on the same system, `rand()` produces the same sequence of numbers. On the author’s machine, for example, executing these three statements will always produce the numbers 130, 10982, and 1090.

```
cout << rand() << endl << rand() << endl << rand() << endl;
```

Why? The `rand()` function’s algorithm uses a value called the `seed` to control how to generate the numbers. By default, the seed value is 1. If you change the seed to a different value, the sequence of random numbers will be different. To change the seed, use the `srand(seed)` function in the `cstdlib` header file. To ensure that the seed value is different each time you run the program, use `time(0)`. As discussed in Section 2.10, “Case Study: Displaying the Current Time,” invoking `time(0)` returns the current time in seconds elapsed since the time 00:00:00 on January 1, 1970 GMT. So, the following code will display a random integer with a random seed.

```
srand(time(0));
cout << rand() << endl;
```

To obtain a random integer between 0 and 9, use

```
rand() % 10
```

The program may be set up to work as follows:

- 1. Generate two single-digit integers into `number1` and `number2`.
- 2. If `number1` < `number2`, swap `number1` with `number2`.
- 3. Prompt the student to answer “What is `number1` – `number2`?”
- 4. Check the student’s answer and display whether it is correct.

The complete program is shown in Listing 3.4.

### LISTING 3.4 SubtractionQuiz.cpp

```
#include <iostream>
#include <ctime> // for time function
#include <cstdlib> // for rand and srand functions

using namespace std;

int main()
{
  // 1. Generate two random single-digit integers
  srand(time(0)); // set a seed
  int number1 = rand() % 10; // random number1
  int number2 = rand() % 10; // random number2

  // 2. If number1 < number2, swap number1 with number2
  if (number1 < number2)
```
