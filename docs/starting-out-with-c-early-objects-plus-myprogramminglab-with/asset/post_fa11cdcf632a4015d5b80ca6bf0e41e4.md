
- An expression that has the value 0 is considered false by the if statement. This includes the bool value false, which is equivalent to 0.

- An expression that has any value other than 0 is considered true. This includes the bool value true, which is equivalent to 1.

The fact that the if statement considers any nonzero value as true opens many possibilities. Relational expressions are not the only conditions that may be tested. For example, if the variable value is an integer, the following is a legal if statement in C++:

```
if (value)
    cout << "It is True!";
```

If value contains any number other than 0, the if condition will evaluate to true, and the message “It is True!” will be displayed. If value is set to 0, however, the if condition will evaluate to false, and the cout statement will be skipped. Here is another example:

```
if (x + y)
    cout << "It is True!";
```

In this statement the sum of x and y is tested. If the sum is 0, the expression is considered false; otherwise it is considered true. You may also use the return value of a function call as a conditional expression. Here is an example that uses the pow function:

```
if (pow(a, b))
    cout << "It is True!";
```

This if statement uses the pow function to raise a to the power of b. If the result is anything other than 0, the cout statement will be executed.

## Flags

A flag is a variable that signals whether or not some condition currently exists in a program. Because bool variables hold the values true and false, they are the perfect type of variables to use for flags. When the flag variable is set to true, it means the condition does exist. When the flag variable is set to false, it means that the condition does not exist, at least not yet.

For example, suppose a program that calculates sales commissions has a Boolean variable, defined and initialized as shown here:

```
bool salesQuotaMet = false;
```

In the program, the salesQuotaMet variable is used as a flag to indicate whether a salesperson has met the sales quota. When we define the variable, we initialize it with false because we do not yet know if the salesperson has met the quota. Assuming a variable named sales holds the amount of sales, code similar to the following might appear in the program.

```
if (sales > QUOTA_AMOUNT)
    salesQuotaMet = true;
```

If the test condition is true (i.e., sales is greater than or equal to the QUOTA_AMOUNT), the flag salesQuotaMet is set to true. Otherwise, it remains false.

Later in the program we might test the flag in the following way:

```
if (salesQuotaMet)
cout << "You have met your sales quota\n";
```

This code displays “You have met your sales quota” if the bool variable salesQuotaMet is true. Otherwise, it does not display anything. Notice that we did not have to use the == operator to explicitly compare the salesQuotaMet variable with the value true. The above code is equivalent to the following:

```
if (salesQuotaMet == true)
cout << "You have met your sales quota\n";
```

## Integer Flags

Integer variables may also be used as flags. This is because in C++ the value 0 is considered false, and any nonzero value is considered true. In the sales commission program previously described, we could define the salesQuotaMet variable with the following statement:

```
int salesQuotaMet = 0; // 0 means false
```

As before, we initialize the variable with 0, meaning false, because we do not yet know if the sales quota has been met. After the sales have been calculated, we can use code similar to the following:

```
if (sales >= QUOTA_AMOUNT)
salesQuotaMet = 1; // 1 means true
```

Later in the program we could test the flag like this:

```
if (salesQuotaMet) // Any value other than 0 evaluates to true
cout << "You have met your sales quota\n";
```

This is equivalent to the following:

```
if (salesQuotaMet != 0)
cout << "You have met your sales quota\n";
```

![](img/9245f44394d422ccff065269d9e9978e_194_0.png)

## Checkpoint

- 4.5 Write an if statement that performs the following logic: if the value of variable price is greater than 500, then assign 0.2 to the variable discountRate.

- 4.6 Write an if statement that multiplies payRate by 1.5 if hours is greater than 40.

- 4.7 Write an if statement that performs the following logic: if the variable sales is greater than 50,000, then assign 0.25 to the commissionRate variable, and assign 250 to the bonus variable.

- 4.8 TRUE OR FALSE: Both of the following if statements perform the same operation.

```
if (calls == 20)
rate *= 0.5;
```

```
if (calls == 20)
rate *= 0.5;
```

- 4.9 Write an if statement that performs the following logic: if the variable named ticketsSold is equal to 200, then set the Boolean flag variable soldout to true.

- 4.10 Write an if statement that prints “The performance is sold out” if the Boolean flag variable soldout is set to true.

- 4.11 Although the following code segments are syntactically correct, each contains an error. Locate the error and indicate what is wrong.

- A)

```
hours = 12;
 if (hours > 40);
 cout << " hours qualifies for over-time.\n";
```

- B)

```
interestRate = .05;
 if (interestRate = .07)
 cout << "This account is earning the maximum rate.\n";
```

- C)

```
interestRate = .05;
 if (interestRate > .07)
 cout << "This account earns a $10 bonus.\n";
 balance += 10.0;
```

## 4.3 The if/else Statement

CONCEPT: The if/else statement will execute one set of statements when the if condition is true, and another set when the condition is false.

The if/else statement is an expansion of the if statement. Figure 4-4 shows the general format of this statement and a flowchart visually depicting how it works.

### Figure 4-4

```
if ( condition )
 {
 statement set 1;
 }
 else
 {
 statement set 2;
 }
```

![](img/9245f44394d422ccff065269d9e9978e_195_0.png)

As with the if statement, a condition is tested. If the condition is true, a block containing one or more statements is executed. If the condition is false, however, a different group of statements is executed. Program 4-3 uses the if/else statement along with the modulus operator to determine if a number is odd or even.

Program 4-3

```cpp
// This program uses the modulus operator to determine
// if a number is odd or even. If the number is evenly divisible
// by 2, it is an even number. A remainder indicates it is odd.
#include <iostream>
using namespace std;

int main()
{
   int number;

   cout << "Enter an integer and I will tell you if it\n";
   cout << "is odd or even. ";
   cin >> number;
   if (number % 2 == 0)
       cout << number << " is even.\n";
   else
       cout << number << " is odd.\n";
   return 0;
}
```

Program Output with Example Input Shown in Bold

```
Enter an integer and I will tell you if it
is odd or even. 17[Enter]
17 is odd.
```

The else part at the end of the if statement specifies one or more statements that are to be executed when the condition is false. When number % 2 does not equal 0, a message is printed indicating the number is odd. Note that the program will only take one of the two paths in the if/else statement. If you think of the statements in a computer program as steps taken down a road, consider the if/else statement as a fork in the road. It causes program execution to follow one of two mutually exclusive paths.

Notice the programming style used to construct the if/else statement. The word else is at the same level of indentation as if. The statements whose execution are controlled by the if and by the else are both indented one level. This makes the two possible paths of execution visually clear to anyone reading the code.

## When to Use if and When to Use if/else

Sometimes new programming students are unsure whether to use two separate if statements or a single if/else statement when two possible conditions exist. Here is the basic rule. If both conditions could be true or both could be false, use two separate if statements. Here is an example:

```cpp
if (score >= 60)
    cout << "You passed. \n";    // Use 2 if statements here
if (score >= 80)
    cout << "Good job. \n";
```
