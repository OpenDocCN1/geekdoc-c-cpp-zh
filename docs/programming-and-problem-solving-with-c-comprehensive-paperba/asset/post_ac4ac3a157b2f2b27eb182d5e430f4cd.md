
```cpp
void EvaluateCholesterol(ofstream& healthProfile, string name)
// This function inputs HDL (good cholesterol) and LDL (bad
// cholesterol) and prints out a health message based on their
// values on file healthProfile.
{
   int HDL;
   int LDL;

   // Prompts for and enter HDL and LDL
   cout << "Enter HDL for " << name << ": ";
   cin >> HDL;
   cout << "Enter LDL for " << name << ": ";
   cin >> LDL;
   float ratio = static_cast<float>(HDL) /
      static_cast<float>(LDL); // Calculate HDL to LDL ratio

   healthProfile << "Cholesterol Profile " << endl
      << " HDL: " << HDL << " LDL: " << LDL << endl
      << " Ratio: " << fixed << setprecision(4)
      << ratio << endl;

   // Print message based on HDL value
   if (HDL < 40)
      healthProfile << " HDL is too low" << endl;
   else if (HDL < 60)
      healthProfile << " HDL is okay" << endl;
   else
      healthProfile << " HDL is excellent" << endl;

   // Print message based on LDL value
   if (LDL < 100)
      healthProfile << " LDL is optimal" << endl;
   else if (LDL < 130)
      healthProfile << " LDL is near optimal" << endl;
   else if (LDL < 160)
      healthProfile << " LDL is borderline high" << endl;
   else if (LDL < 190)
      healthProfile << " LDL is high" << endl;
   else
      healthProfile << " LDL is very high" << endl;

   if (ratio > 0.3)
      healthProfile << " Ratio of HDL to LDL is good"
         << endl;
   else
      healthProfile << " Ratio of HDL to LDL is not good"
         << endl;
}
/********************************************************************
void EvaluateBMI(ofstream& healthProfile, string name )
// This function inputs weight in pounds and height in inches and
// calculates the body mass index. Input in English weights.
```

## Problem-Solving Case Study

```
{
    const int BMI_CONSTANT = 703; // Constant in English formula
    int pounds;
    int inches;

    // Enter the patient's weight and height
    cout << "Enter the weight in pounds for " << name << ": ";
    cin >> pounds;
    cout << "Enter the height in inches for " << name << ": ";
    cin >> inches;

    int bodyMassIndex = pounds * BMI_CONSTANT / (inches * inches);

    healthProfile << "Body Mass Index Profile" << endl
        << " Weight: " << pounds << " Height: "
        << inches << endl;
    healthProfile << " Body mass index is " << bodyMassIndex
        << endl;
    healthProfile << " Interpretation of BMI " << endl;

    // Print interpretation of BMI
    if (bodyMassIndex < 20)
        healthProfile << " Underweight"
            << endl;
    else if (bodyMassIndex <= 25)
        healthProfile << " Normal" << endl;
    else if (bodyMassIndex <= 30)
        healthProfile << " Overweight"
            << endl;
    else
        healthProfile << " Obese"
            << endl;
}
//**********************************************************************
void EvaluateBloodPressure(ofstream& healthProfile, string name)
    // This function gets blood pressure readings (systolic/diastolic)
    // and prints out a health message based on their values
    // on file healthProfile.
{
    // Declare the blood pressure readings
    int systolic;
    int diastolic;

    // Enter the patient's blood pressure readings
    cout << " Enter the systolic blood pressure reading for "
        << name << ": ";
    cin >> systolic;
    cout << " Enter the diastolic blood pressure reading for "
        << name << ": ";
    cin >> diastolic;

// Print interpretation of systolic reading
healthProfile << "Blood Pressure Profile " << endl
    << "Systolic: " << systolic << endl
    << "Diastolic: " << diastolic << endl;

if (systolic < 120)
    healthProfile << "Systolic reading is optimal" << endl;
else if (systolic < 130)
    healthProfile << "Systolic reading is normal" << endl;
else if (systolic < 140)
    healthProfile << "Systolic reading is high normal" << endl;
else if (systolic < 160)
    healthProfile <<
    "Systolic indicates hypertension Stage 1" << endl;
else if (systolic < 180)
    healthProfile <<
    "Systolic indicates hypertension Stage 2" << endl;
else
    healthProfile <<
    "Systolic indicates hypertension Stage 3" << endl;

// Print interpretation of diastolic reading
if (diastolic < 80)
    healthProfile << "Diastolic reading is optimal" << endl;
else if (diastolic < 85)
    healthProfile << "Diastolic reading is normal" << endl;
else if (diastolic < 90)
    healthProfile << "Diastolic reading is high normal" << endl;
else if (diastolic < 100)
    healthProfile <<
    "Diastolic indicates hypertension Stage 1" << endl;
else if (diastolic < 110)
    healthProfile <<
    "Diastolic indicates hypertension Stage 2" << endl;
else
    healthProfile <<
    "Diastolic indicates hypertension Stage 3" << endl;
}
```

## Problem-Solving Case Study

Here is sample input and output.

### Console

```
Enter the patient's first name: Stephen
Enter the patient's last name: Stark
Enter the patient's middle initial: S
Enter HDL for Stephen S. Stark: 60
Enter LDL for Stephen S. Stark: 120
Enter the weight in pounds for Stephen S. Stark: 180
Enter the height in inches for Stephen S. Stark: 72
Enter the systolic blood pressure reading for Stephen S. Stark: 130
Enter the diastolic blood pressure reading for Stephen S. Stark: 80
```

### File Profile

```
Patient's name Steven S. Stark
Cholesterol Profile
HDL: 60 LDL: 120
Ratio: 0.5000
HDL is excellent
LDL is near optimal
Ratio of HDL to LDL is good
Body Mass Index Profile
Weight: 180 Height: 72
Body mass index is 24
Interpretation of BMI
Normal
Blood Pressure Profile
Systolic: 130 Diastolic: 80
Systolic reading is high normal
Diastolic reading is normal
```

TESTING: There are nine inputs to this program: two strings and a character in Name, two integer values in EvaluateCholesterol, two floating-point values in EvaluateBMI, and two integer values in EvaluateBloodPressure. The input to Name is just printed, so a simple test to see that it does read in and concatenate its input is sufficient. Each of the other functions needs to be checked separately, choosing values that occur at the break points in the if statements of each function. We demonstrate this testing process in the Testing and Debugging section.

## SOFTWARE ENGINEERING TIP Conceptual Versus Physical Hiding of a Function Implementation

![](img/072322c3be4443731901ac3fb2a79d1a_472_0.png)

Although program **Profile** is quite complex, the **main** function looks simple; it doesn't even contain a control structure. All of the control structures are contained within the individual functions. This is an example of how the complexity of a program is hidden by reducing each of the major control structures to an abstract action performed by a function call. In the **Profile** program, for example, evaluating a patient's BMI is an abstract action that appears as a call to **EvaluateBMI**. The logical properties of the action are separated from its implementation. This aspect of a design is called **control abstraction**.

Control abstraction can serve as a guideline for deciding which modules to code as functions and which to code directly. If a module contains a control structure, it is a good candidate for being implemented as a function. Even if a module does not contain a control structure, however, you still want to consider other factors. Is the module lengthy, or is it called from more than one place? If so, you should use a function.

Somewhat related to control abstraction is the concept of **functional cohesion**, which states that a module should perform exactly one abstract action. If you can state the action that a module performs in one sentence with no conjunctions (**and**s), then it is highly cohesive. A module that has more than one primary purpose lacks cohesion. Apart from **main**, all of the functions in program **Profile** have good cohesion.

A module that only partially fulfills a purpose also lacks cohesion. Such a module should be combined with whatever other modules are directly related to it. For example, it would make no sense to have a separate function that prints the first digit of a date, because printing a date is one abstract action.

A third and related aspect of a module's design is its communication complexity, which reflects the amount of data that passes through a module's interface—for example, the number of arguments. A module's **communication complexity** is often an indicator of its cohesiveness. Usually, if a module requires a large number of arguments, either it is trying to accomplish too much or it is only partially fulfilling a purpose. In such a case, you should step back and see if there is an alternative way of dividing up the problem so that a minimal amount of data is communicated between modules. The modules in **Profile** have low communication complexity.

Control abstraction. The separation of the logical properties of an action from its implementation.
Functional cohesion. The principle that a module should perform exactly one abstract action.
Communication complexity. A measure of the quantity of data passing through a module's interface.

## Testing and Debugging

One of the advantages of a modular design is that you can test the program long before the code has been written for all of the modules. If we test each module individually, then we can assemble the modules into a complete program with much greater confidence that the program is correct. In this section, we introduce a technique for testing a module separately.
