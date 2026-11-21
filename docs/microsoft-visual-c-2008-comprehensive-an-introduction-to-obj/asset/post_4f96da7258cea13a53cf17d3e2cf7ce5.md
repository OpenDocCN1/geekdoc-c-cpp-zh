
Using this code, if a saleAmount is $5000, the first if statement executes. The Boolean expression (saleAmount >= 1000) evaluates as true, and 0.08 is correctly assigned to commissionRate. However, when a saleAmount is $5000, the next if expression, (saleAmount > 500), also evaluates as true, so the commissionRate, which was 8%, is incorrectly reset to 6%.

A partial solution to this problem is to use an else statement following the if (saleAmount >= 1000) expression:

```
if (saleAmount >= 1000)
   commissionRate = 0.08;
else if (saleAmount >= 500)
   commissionRate = 0.06;
else if (saleAmount < 499)
   commissionRate = 0.05;
```

> DON'T DO IT
> If the logic reaches this point, the expression is always true, so it is a waste of time to make this decision.

> NOTE The last two logical tests in this code are sometimes called else-if statements because each else and its subsequent if are placed on the same line. When the else-if format is used to test multiple cases, programmers frequently forego the traditional indentation and align each else-if with the others.

With this code, when the saleAmount is $5000, the expression (saleAmount >= 1000) is true and the commissionRate becomes 8%; then the entire if structure ends. When the saleAmount is not greater than or equal to $1000 (for example, $800), the first if expression is false and the else statement executes and correctly sets the commissionRate to 6%.

This version of the code works, but it is somewhat inefficient. When the saleAmount is any amount that is at least $500, either the first if sets commissionRate to 8% for amounts of at least $1000, or its else sets commissionRate to 6% for amounts of at least $500. In either of these two cases, the Boolean value tested in the next statement, if (saleAmount <= 499), is always false. After you know that the saleAmount is not at least $500, rather than asking if (saleAmount < 499), it is easier and more efficient to use an else. If the saleAmount is not at least $1000 and is also not at least $500, it must by default be less than or equal to $499. The improved code is as follows:

```
if (saleAmount >= 1000)
   commissionRate = 0.08;
else if (saleAmount >= 500)
   commissionRate = 0.06;
else commissionRate = 0.05;
```

In other words, because this example uses three commission rates, two boundaries should be checked. If there were four rates, there would be three boundaries, and so on.

Within a nested if-else, it is most efficient to ask the most likely question first. In other words, if you know that most saleAmount values are over $1000, compare saleAmount to that value first. That way, you most frequently avoid asking multiple questions. If, however, you know that most saleAmounts are small, you should ask if (saleAmount < 500) first.

### USING AND AND OR APPROPRIATELY

Beginning programmers often use the AND operator when they mean to use OR, and often use OR when they should use AND. Part of the problem lies in the way we use the English language. For example, your boss might request, “Print an error message when an employee’s hourly pay rate is under $5.65 and when an employee’s hourly pay rate is over $60.” Because your boss used the word “and” in the request, you might be tempted to write a program statement like the following:

```
if(payRate < 5.65 && payRate > 60)
Console.WriteLine("Error in pay rate");
```

![](img/eb7f478c8faf5839c481ed4df6f56c8b_143_0.png)

However, as a single variable, no payRate value can ever be both below 5.65 and over 60 at the same time, so the print statement can never execute, no matter what value the payRate has. In this case, you must write the following statement to print the error message under the correct circumstances:

```
if(payRate < 5.65 || payRate > 60)
Console.WriteLine("Error in pay rate");
```

![](img/eb7f478c8faf5839c481ed4df6f56c8b_143_1.png)

Similarly, your boss might request, “Print the names of those employees in departments 1 and 2.” Because the boss used the word “and” in the request, you might be tempted to write the following:

```
if(department == 1 && department == 2)
Console.WriteLine("Name is: {0}", name);
```

![](img/eb7f478c8faf5839c481ed4df6f56c8b_143_2.png)

However, the variable department can never contain both a 1 and a 2 at the same time, so no employee name will ever be printed, no matter what department the employee is in.

### USING NOT CORRECTLY

Whenever you use negatives, it is easy to make logical mistakes. For example, suppose your boss says, “Make sure if the sales code is not 'A' or 'B', the customer gets a 10% discount. You might be tempted to code the following:

```
if(salesCode != 'A' || salesCode != 'B')
discount = 0.10;
```

![](img/eb7f478c8faf5839c481ed4df6f56c8b_143_2.png)

However, this logic will result in every customer receiving the 10% discount because every salesCode is either not ‘A’ or not ‘B’. For example, a salesCode of ‘A’ is not ‘B’. The statement above is always true. The correct statement is either one of the following:

```
if(salesCode != 'A' && salesCode != 'B')
discount = 0.10;
```

```
if(!(salesCode == 'A' || salesCode == 'B'))
discount = 0.10;
```

## CHAPTER THREE

In the first example, if the salesCode is not 'A' and it also is not 'B', then the discount is applied correctly. In the second example, if the salesCode is 'A' or 'B', the inner Boolean expression is true, and the NOT operator (!) changes the evaluation to false, not applying the discount for 'A' or 'B' sales. You also could avoid the confusing negative situation by asking questions in a positive way, as in the following:

```
if(salesCode == 'A' || salesCode == 'B')
    discount = 0;
else
    discount = 0.10;
```

### TWO TRUTHS AND A LIE: AVOIDING COMMON ERRORS WHEN MAKING DECISIONS

- 1. If you want to display "OK" when userEntry is 12 and when it is 13, then the following is a usable C# statement:
  if(userEntry == 12 && userEntry == 13)
  Console.WriteLine("OK");

- 2. If you want to display "OK" when userEntry is 20 or when highestScore is at least 70, then the following is a usable C# statement:
  if(userEntry == 20 || highestScore >= 70)
  Console.WriteLine("OK");

- 3. If you want to display "OK" when userEntry is anything other than 99 or 100, then the following is a usable C# statement:
  if(userEntry != 99 && userEntry != 100)
  Console.WriteLine("OK");

### YOU DO IT

### USING if-else STATEMENTS

In the next steps, you will write a program that requires using multiple, nested if-else statements to accomplish its goal—determining whether any of the three integers entered by a user are equal.

To create a program that uses nested if–else statements:

- 1. Open a new text file and write the first lines necessary for a CompareThreeNumbers class.

```
using System;
public class CompareThreeNumbers
{
```

- 2. Begin a Main() method by declaring a string for input and three integers that will hold the input values.

```
public static void Main()
{
    string numberString;
    int num1, num2, num3;
}
```

- 3. Add the statements that retrieve the three integers from the user and assign them to the appropriate variables.

```
Console.Write("Enter an integer ");
numberString = Console.ReadLine();
num1 = Convert.ToInt32(numberString);
Console.Write("Enter an integer ");
numberString = Console.ReadLine();
num2 = Convert.ToInt32(numberString);
Console.Write("Enter an integer ");
numberString = Console.ReadLine();
num3 = Convert.ToInt32(numberString);
```

In Chapter 6, you will learn to write methods, avoiding repetitive code like that shown here.

- 4. If the first number and the second number are equal, there are two possibilities: either the first is also equal to the third, in which case all three numbers are equal, or the first is not equal to the third, in which case only the first two numbers are equal. Insert the following code:

```
if(num1 == num2)
    if(num1 == num3)
        Console.WriteLine("All three numbers are equal");
    else
        Console.WriteLine("First two are equal");
```

- 5. If the first two numbers are not equal, but the first and third are equal, print an appropriate message. For clarity, the else should vertically align under if (num1 == num2).

```
else
    if(num1 == num3)
        Console.WriteLine("First and last are equal");
```

- 6. When num1 and num2 are not equal, and num1 and num3 are not equal, but num2 and num3 are equal, display an appropriate message. For clarity, the else should vertically align under if (num1 == num3).

```
else
    if(num2 == num3)
        Console.WriteLine("Last two are equal");
```

- 7. Finally, if none of the pairs (num1 and num2, num1 and num3, or num2 and num3) is equal, display an appropriate message. For clarity, the else should vertically align under if (num2 == num3).
