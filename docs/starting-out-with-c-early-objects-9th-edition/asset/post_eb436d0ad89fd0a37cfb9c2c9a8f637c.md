
## Table 4-7 Logical AND

| Expression | Value of the Expression |
| :--- | :--- |
| false && false | false (0) |
| false && true | false (0) |
| true && false | false (0) |
| true && true | true (1) |

**NOTE:** If the subexpression on the left side of an && operator is false, the expression on the right side will not be checked. Because the entire expression is false if even just one of the subexpressions is false, it would waste CPU time to check the remaining expression. This is called *short-circuit evaluation*.

The && operator can be used to simplify programs that otherwise would use nested if statements. Program 4-12 is similar to Program 4-11, which determines if a bank customer qualifies for a special interest rate. However, Program 4-12 uses the logical && operator instead of nested if statements.

## Program 4-12

```cpp
1 // This program determines whether a loan applicant qualifies for
2 // a special loan interest rate. It uses the && logical operator.
3 #include <iostream>
4 using namespace std;
5
6 int main()
7 {
8    char employed,       // Currently employed? (Y or N)
9         recentGrad;    // Recent college graduate? (Y or N)
10
11   // Is the applicant employed and a recent college graduate?
12   cout << "Answer the following questions\n";
13   cout << "with either Y for Yes or N for No.\n";
14
15   cout << "Are you employed? ";
16   cin >> employed;
17   cout << "Have you graduated from college in the past two years? ";
18   cin >> recentGrad;
19
20 // Determine the applicant's loan qualifications
21 if (employed == 'Y' && recentGrad == 'Y') // Uses logical AND
22 cout << "\nYou qualify for the special interest rate.\n";
23 else
24 { cout << "\nYou must be employed and have graduated from college\n"
25 << "in the past two years to qualify "
26 << "for the special interest rate.\n";
27 }
28 return 0;
29 }
```

### Program Output with Example Input Shown in Bold

Answer the following questions
with either Y for Yes or N for No.
Are you employed? Y[Enter]
Have you graduated from college in the past two years? N[Enter]

You must be employed and have graduated from college
in the past two years to qualify for the special interest rate.

Note that although this program is similar to Program 4-11, it is not the exact logical equivalent. In Program 4-12 the following message displays any time the applicant does not qualify for the special rate: “You must be employed and have graduated from college in the past two years to qualify for the special interest rate.” Program 4-11 displays different messages when the loan applicant does not qualify, depending on why they failed to qualify.

## The || Operator

The || operator is known as the logical OR operator. It takes two expressions as operands and creates an expression that is true when either of the subexpressions is true. Here is an example of an if statement that uses the || operator:

```cpp
if ((temperature < 20) || (temperature > 100))
cout << "The temperature is in the danger zone.";
```

The cout statement will be executed if temperature is less than 20 OR temperature is greater than 100. If either relational test is true, the entire expression is true and the cout statement is executed.

> NOTE: The two things being ORed should both be logical expressions that evaluate to true or false. It would not be correct to write the if condition like this:
> if (temperature < 20 || > 100)

> NOTE: There is no || key on the computer keyboard. Use two | symbols. This symbol is on the backslash key. Press Shift and backslash to type it.

### Table 4-8 Logical OR

| Expression | Value of the Expression |
| :--- | :--- |
| false || false | false (0) |
| false || true | true (1) |
| true || false | true (1) |
| true || true | true (1) |

All it takes for an OR expression to be true is for one of the subexpressions to be true. It doesn't matter if the other subexpression is false or true.

Program 4-13 performs different tests to qualify a person for a loan. This one determines if the customer earns at least $35,000 per year or has been employed for more than five years.

## Program 4-13

```cpp
1 // This program determines whether or not an applicant qualifies
2 // for a loan. It uses the logical || operator.
3 #include <iostream>
4
5 using namespace std;
6
7 int main()
8 {
9    const double MIN_INCOME = 35000.0;
10   const int MIN_YEARS = 5;
11
12   double income;   // Annual income
13   int years;       // Years at the current job
14
15   // Get annual income and years on the job
16   cout << "What is your annual income? ";
17   cin >> income;
18   cout << "How many years have you worked at your current job? ";
19   cin >> years;
20
21   // Determine if the applicant qualifies for a loan
22   if (income >= MIN_INCOME || years > MIN_YEARS)   // Uses logical OR
23      cout << "You qualify for a loan.\n";
24   else
25   {  cout << "\nYou must earn at least $" << MIN_INCOME
26        << " or have been employed \n"
27        << "for more than " << MIN_YEARS << " years "
28        << "to qualify for a loan.\n";
29   }
30   return 0;
31 }
```

### Program Output with Example Input Shown in Bold

What is your annual income? **40000**[Enter]
How many years have you worked at your current job? **2**[Enter]
You qualify for a loan.

### Program Output with Other Example Input Shown in Bold

What is your annual income? **20000**[Enter]
How many years have you worked at your current job? **7**[Enter]
You qualify for a loan.

### Program Output with Other Example Input Shown in Bold

What is your annual income? **30000**[Enter]
How many years have you worked at your current job? **3**[Enter]
You must earn at least $35000 or have been employed
for more than 5 years to qualify for a loan.

The message “You qualify for a loan,” is displayed when either or both expressions
income >= MIN_INCOME or years > MIN_YEARS are true. If both of these are false, the
disqualifying message is printed.

> **NOTE:** The || operator also performs short-circuit evaluation. If the subexpression
> on the left side of an || operator is true, the subexpression on the right side will not
> be checked because it is only necessary for one of the subexpressions to be true for
> the whole expression to evaluate to true.

## The ! Operator

The ! operator performs a logical NOT operation. It takes an operand and reverses its
truth or falsehood. In other words, if the expression is true, the ! operator returns false,
and if the expression is false, it returns true. Here is an if statement using the ! operator:

```cpp
if (!(temperature > 100))
   cout << "You are below the maximum temperature.\n";
```

First, the expression (temperature > 100) is tested to be true or false. Then the ! operator
is applied to that value. If the expression (temperature > 100) is true, the ! operator returns
false. If it is false, the ! operator returns true. In the example, it is equivalent to asking “is the
temperature not greater than 100?” or “is it false that the temperature is greater than 100?”

### Table 4-9

| Expression | Value of the Expression |
|---|---|
| !false | true (1) |
| !true | false (0) |

Program 4-14 performs the same task as Program 4-13. The if statement, however, uses the ! operator to determine if it is false that the applicant makes at least $35,000 or has been on the job more than five years.

## Program 4-14

```cpp
// This program determines whether or not an applicant
// qualifies for a loan. It uses the ! logical operator
// to reverse the logic of the if statement.
#include <iostream>
using namespace std;

int main()
{
   const double MIN_INCOME = 35000.0;
   const int MIN_YEARS = 5;

   double income;   // Annual income
   int years;       // Years at the current job

   // Get annual income and years on the job
   cout << "What is your annual income? ";
   cin >> income;
   cout << "How many years have you worked at your current job? ";
   cin >> years;

   // Determine if the applicant qualifies for a loan
   if ( !(income >= MIN_INCOME || years > MIN_YEARS) ) // Uses logical NOT
   {
      cout << "\nYou must earn at least $" << MIN_INCOME
           << " or have been employed \n"
           << "for more than " << MIN_YEARS << " years "
           << "to qualify for a loan.\n";
   }
   else
      cout << "You qualify for a loan.\n";
   return 0;
}
```

Program Output 4-14 is the same as that of Program 4-13.
