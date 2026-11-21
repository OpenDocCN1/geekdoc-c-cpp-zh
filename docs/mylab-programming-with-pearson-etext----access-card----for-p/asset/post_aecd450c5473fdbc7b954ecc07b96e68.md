
## DISPLAY 3.4 The Importance of Braces

```
//Illustrates the importance of using braces in if-else statements.
#include <iostream>
using namespace std;
int main( )
{
    double fuel_gauge_reading;

    cout << "Enter fuel gauge reading: ";
    cin >> fuel_gauge_reading;

    cout << "First with braces:\n";
    if (fuel_gauge_reading < 0.75)
    {
        if (fuel_gauge_reading < 0.25)
            cout << "Fuel very low. Caution!\n";
    }
    else
    {
        cout << "Fuel over 3/4. Don't stop now!\n";
    }

    cout << "Now without braces:\n";
    if (fuel_gauge_reading < 0.75)
        if (fuel_gauge_reading < 0.25)
            cout << "Fuel very low. Caution!\n";
    else
        cout << "Fuel over 3/4. Don't stop now!\n";

    return 0;
}
```

This indenting is nice, but is not what the computer follows.

### Sample Dialogue 1

```
Enter fuel gauge reading: 0.1
First with braces:
Fuel very low. Caution!
Now without braces:
Fuel very low. Caution!
```

Braces make no difference in this case, but see Dialogue 2.

### Sample Dialogue 2

```
Enter fuel gauge reading: 0.5
First with braces:
Now without braces:
Fuel over 3/4. Don't stop now!
```

There should be no output here, and thanks to braces, there is none.

Incorrect output from the version without braces.

the rule! Change the rules! You are the boss! Always tell the compiler what you want it to do and the compiler will then do what you want. How do you tell the compiler what you want? You use braces. Braces in nested statements are like parentheses in arithmetic expressions. The braces tell the compiler how to group things, rather than leaving them to be grouped according to default conventions, which may or may not be what you want. To avoid problems and to make your programs easier to read, place braces { and } around substatements in if-else statements, as we have done in the first if-else statement in Display 3.4.

### rule for pairing else's with if's

For very simple substatements, such as a single assignment statement or a single cout statement, you can safely omit the braces. In Display 3.4, the braces around the following substatement (within the first if-else statement) are not needed.

```
cout << "Fuel over 3/4. Don't stop now!\n";
```

However, even in these simple cases, the braces can sometimes aid readability. Some programmers advocate using braces around even the simplest substatements when they occur within if-else statements, which is what we have done in the first if-else statement in Display 3.4.

## Multiway if-else Statements

An if-else statement is a two-way branch. It allows a program to choose one of two possible actions. Often you will want to have a three- or four-way branch so that your program can choose between more than two alternative actions. You can implement such multiway branches by nesting if-else statements. By way of example, suppose you are designing a game-playing program in which the user must guess the value of some number. The number can be in a variable named number, and the guess can be in a variable named guess. If you wish to give a hint after each guess, you might design the following pseudocode:

```
Output "Too high." when guess > number.
Output "Too low." when guess < number.
Output "Correct!" when guess == number.
```

Any time a branching action is described as a list of mutually exclusive conditions and corresponding actions, as in this example, it can be implemented by using a nested if-else statement. For example, this pseudocode translates to the following code:

```
if (guess > number)
    cout << "Too high.";
else if (guess < number)
    cout << "Too low.";
else if (guess == number)
    cout << "Correct!";
```

The indenting pattern used here is slightly different from what we have advocated previously. If we followed our indenting rules, we would produce something like the following:

```
if (guess > number)
    cout << "Too high. ";
else
    if (guess < number)
        cout << "Too low. ";
    else
        if (guess == number)
            cout << "Correct!";
```

Use the previous indenting pattern rather than this one.

This is one of those rare cases in which you should not follow our general guidelines for indenting nested statements. The reason is that by lining up all the `else`s, you also line up all the condition/action pairs and so make the layout of the program reflect your reasoning. Another reason is that even for not-too-deeply nested `if-else` statements, you can quickly run out of space on your page!

Since the conditions are mutually exclusive, the last `if` in the nested `if-else` statement above is superfluous and can be omitted, but it is sometimes best to include it in a comment as follows:

```
if (guess > number)
    cout << "Too high. ";
else if (guess < number)
    cout << "Too low. ";
else //(guess == number)
    cout << "Correct!";
```

You can use this form of multiple-branch `if-else` statement even if the conditions are not mutually exclusive. Whether the conditions are mutually exclusive or not, the computer will evaluate the conditions in the order in which they appear until it finds the first condition that is `true` and then it will execute the action corresponding to this condition. If no condition is `true`, no action is taken. If the statement ends with a plain `else` without any `if`, then the last statement is executed when all the conditions are `false`.

### Multiway if-else Statement

### SYNTAX

```
if (Boolean_Expression_1)
    Statement_1
else if (Boolean_Expression_2)
    Statement_2
.
.
.
else if (Boolean_Expression_n)
    Statement_n
else
    Statement_For_All_Other_Possibilities
```

```
if ((temperature < -10) && (day == SUNDAY))
    cout << "Stay home.";
else if ((temperature < -10) && (day != SUNDAY)) //and day != SUNDAY
    cout << "Stay home, but call work.";
else if (temperature <= 0) //and temperature >= -10
    cout << "Dress warm.";
else //temperature > 0
    cout << "Work hard and play hard.";
```

The Boolean expressions are checked in order until the first true Boolean expression is encountered, and then the corresponding statement is executed. If none of the Boolean expressions is true, then the Statement_For_All_Other_Possibilities is executed.

## PROGRAMMING EXAMPLE State Income Tax

Display 3.5 contains a program that uses a multiway if-else statement. The program takes the taxpayer's net income rounded to a whole number of dollars and computes the state income tax due on this net income. This state computes tax according to the following tax rate schedule:

- 1. No tax is paid on the first $15,000 of net income.
- 2. A tax of 5 percent is assessed on each dollar of net income from $15,001 to $25,000.
- 3. A tax of 10 percent is assessed on each dollar of net income over $25,000.

The program defined in Display 3.5 uses a multiway if-else statement with one action for each of these three cases. The condition for the second case is actually more complicated than it needs to be. The computer will not get to the second condition unless it has already tried the first condition and found it to be false. Thus, you know that whenever the computer tries the second condition, it will know that net_income is greater than 15000. Hence, you can replace the line

```
else if ((net_income > 15000) && (net_income <= 25000))
```

with the following, and the program will perform exactly the same:

```
else if (net_income <= 25000)
```

## DISPLAY 3.5 Multiway if-else Statement

```
//Program to compute state income tax.
#include <iostream>
using namespace std;
//This program outputs the amount of state income tax due computed
//as follows: no tax on income up to $15,000; 5% on income between
//$15,001 and $25,000; 10% on income over $25,000.
int main( )
{
 int net_income;
 double tax_bill;
 double five_percent_tax, ten_percent_tax;

 cout << "Enter net income (rounded to whole dollars) $";
 cin >> net_income;

 if (net_income <= 15000)
 tax_bill = 0;
 else if ((net_income > 15000) && (net_income <= 25000))
 //% of amount over $15,000
 tax_bill = (0.05 * (net_income - 15000));
 else //net_income > $25,000
 {
 //five_percent_tax = 5% of income from $15,000 to $25,000.
 five_percent_tax = 0.05 * 10000;
 //ten_percent_tax = 10% of income over $25,000.
 ten_percent_tax = 0.10 * (net_income - 25000);
 tax_bill = (five_percent_tax + ten_percent_tax);
 }

 cout.setf(ios::fixed);
 cout.setf(ios::showpoint);
 cout.precision(2);
 cout << "Net income = $" << net_income << endl
 << "Tax bill = $" << tax_bill << endl;

 return 0;
}
```

### Sample Dialogue

```
Enter net income (rounded to whole dollars) $25100
Net income = $25100.00
Tax bill = $510.00
```
