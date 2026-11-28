```
```csharp
private bool IsEven(int number)
{
    // Local variable to hold true or false
    bool numberIsEven;

    // Determine whether the number is even.
    if (number % 2 == 0)
    {
        numberIsEven = true;
    }
    else
    {
        numberIsEven = false;
    }

    // Return the result.
    return numberIsEven;
}
```
```

Then you can rewrite the if-else statement so it calls the IsEven method to determine whether number is even:

```
```csharp
if (IsEven(number))
    MessageBox.Show("The number is even.");
else
    MessageBox.Show("The number is odd.");
```
```

Not only is this logic easier to understand, but now you have a method that you can call in the program any time you need to test a number to determine whether it is even. (The Chap06 folder of this book's Student Sample Programs has a project named Even Number that demonstrates the IsEven method.)

# ## Using a Boolean Method to Modularize Input Validation

Boolean methods can be useful for modularizing input validation. When a form has multiple TextBox controls, the input validation usually requires multiple, nested if statements. In many cases, you can simplify the code by creating a Boolean method that performs all the input validation and returns true if all of the input is valid or false if any of it is invalid. In Tutorial 6-5, you will complete an application that uses this approach.

VideoNote
Tutorial 6-5:
Modularizing
Input
Validation
with a Boolean
Method

# ### Tutorial 6-5:
Modularizing Input Validation with a Boolean Method

In addition to regular pay, a company pays its employees an annual bonus. The company also contributes 5 percent of an employee's total compensation (gross pay plus bonus) to a retirement account. In this tutorial, you complete an application that lets you enter an employee's gross pay and bonus amount and calculates the amount of retirement contribution. The project is named Pay and Bonus and is found in the Chap06 folder of this book's Student Sample Programs. Figure 6-25 shows the application's form, which has already been created for you.

+   **Step 1:** Start Visual Studio. Open the project named Pay and Bonus in the Chap06 folder of this book's Student Sample Programs.