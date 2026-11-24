```
// ***************************
// BMI Program
// This program calculates the body mass index (BMI) given a weight
// in pounds and a height in inches and prints a health message
// based on the BMI. Input in English measures.
// The user is prompted to enter the number of cases to be read.
// ***************************
```

This calculation sounds vaguely familiar, but the key is the last statement—the program prompts the user to input the number of data cases to be input. The next step is to examine the declarations.

```
const int BMI_CONSTANT = 703; // Constant in non-metric formula
float weight; // Weight in pounds
float height; // Height in inches
float bodyMassIndex; // Appropriate BMI
int count; // Number of data sets
```

The first four lines are not of interest, but the fifth is. The variable count will be used in the loop. Next we examine the parts of the code that use count:

```
cout << "Enter the number of cases to run." << endl;
cin >> count;
while (count != 0)
{
    ...
    count--;
}
```

Now we have all the information we need:

+   - count is the LCV.
+   - count is initialized by prompting for and reading its value.
+   - count is updated by decrementing its value by 1.
+   - The loop termination condition is when count is equal to 0.

Here is the complete code, with the For statement highlighted:

![](bbox=[0.13, 0.6, 0.85, 0.82])