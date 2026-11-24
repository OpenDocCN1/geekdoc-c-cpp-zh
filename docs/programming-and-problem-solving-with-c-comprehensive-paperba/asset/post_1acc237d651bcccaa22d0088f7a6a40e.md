
## Health Profile

**PROBLEM:** Your grandmother has just come back from the doctor's office and is confused about all the numbers that were used to evaluate her health. The nurse weighed her, took her blood pressure, noted her cholesterol levels from her lab work, and told her to sit down, because the doctor would be in to see her shortly. After half an hour the doctor came in, looked at your grandmother's chart, smiled, and said she was fine. In looking over the report she gave your grandmother, you realize that there could be a market for a program that explains this information to patients. You have a project due in your software engineering class, so you decide to write the program to do exactly that.

Before you can write the input and output from this program, you need to go to the Web and do some research. You find that there are two important types of cholesterol: high-density lipoprotein (HDL: good) and low-density lipoprotein (LDL: bad). The ratio of the two is also important. You find several references that give you interpretations for a range of HDL and LDL values.

The interpretation of your weight depends on a ratio of your weight to your size as represented in the body mass index (BMI). Good! You already have a program to calculate the BMI.

Blood pressure is made up of two values: systolic and diastolic. When talking about blood pressure, the readings are usually given as “something” over “something,” such as 120/80. The first value is the systolic pressure, and the second value is the diastolic pressure.

Now, you have enough information to determine the input.

**INPUT:** Patient's name, HDL, LDL, weight in pounds, height in inches, systolic pressure, and diastolic pressure.

**OUTPUT:** Patient's name, each of the input values, and interpretations of the cholesterol, weight, and blood pressure readings are written on file “Profile.”

**DISCUSSION:** The decomposition of this problem into tasks is very straightforward. The data values are prompted for, entered, and evaluated. The only question is whether to enter the data all at once and evaluate it or whether to have each evaluation module enter its own data. The principle of information hiding suggests that we embed the data-gathering process within the modules that evaluate the data.

Here are the interpretations you found on the Web concerning cholesterol:

| HDL | Interpretation |
| --- | --- |
| < 40 | Too low |
| ≥ 40 and < 60 | Is okay |
| ≥ 60 | Excellent |

| LDL | Interpretation |
| --- | --- |
| < 100 | Optimal |
| ≥ 100 and < 130 | Near optimal |
| ≥ 130 and < 160 | Borderline high |
| ≥ 160 and < 190 | High |
| ≥ 190 | Very high |

## Problem-Solving Case Study

| Ratio HDL/LDL | Interpretation |
|---|---|
| > 0.3 | Ratio is good |
| ≤ 0.3 | Ratio is not good |

Fortunately, you already have the BMI calculator that can simply be turned into a function with the food suggestions removed. What about blood pressure readings? Again, here is what you found on the Web concerning blood pressure readings:

| Systolic | Interpretation |
|---|---|
| < 120 | Optimal |
| < 130 | Normal |
| < 140 | Normal high |
| < 160 | Stage 1 hypertension |
| < 180 | Stage 2 hypertension |
| ≥ 180 | Stage 3 hypertension |

| Diastolic | Interpretation |
|---|---|
| < 80 | Optimal |
| < 85 | Normal |
| < 90 | High normal |
| < 100 | Stage 1 hypertension |
| < 110 | Stage 2 hypertension |
| ≥ 110 | Stage 3 hypertension |

### Main

```
Open output file
If output file not opened okay
    Write error message
    Return 1
Get name
Evaluate cholesterol
Evaluate BMI
Evaluate blood pressure
Close output file
```

### Get Name (Out: String function value)

```
Prompt for first name
Get first name
Prompt for last name
Get last name
Prompt for middle initial
Get middle initial
return first + " " + middle + " " + last
```

## Problem-Solving Case Study

### Evaluate Cholesterol (in/out: healthProfile; in: name)

- Prompt for name's input
- Get data
- Print data
- Evaluate input according to charts
- Print message

Name has been added to the parameter list so that the user can prompt for the specific patient's data. The first two lines can be directly translated into C++. We can print as we evaluate, so these two tasks are implemented together.

### Evaluate Input and Print (in: HDL, LDL)

```
IF (HDL < 40)
Print on healthProfile " HDL is too low"
ELSE IF (HDL < 60)
Print on healthProfile " HDL is okay"
ELSE
Print on healthProfile " HDL is excellent"
IF (LDL < 100)
Print on healthProfile " LDL is optimal"
ELSE IF (LDL < 130)
Print on healthProfile " LDL is near optimal"
ELSE IF (LDL < 160)
Print on healthProfile " LDL is borderline high"
ELSE IF (LDL < 190)
Print on healthProfile " LDL is high"
ELSE
Print on healthProfile " LDL is very high"
IF (ratio > 0.3)
Print on healthProfile " Ratio of HDL to LDL is good";
ELSE
Print on healthProfile " Ratio of HDL to LDL is not good"
```

The algorithm for Evaluate BMI is discussed in Chapter 5. We can use it here by changing only the output. Exercise Blood Pressure is identical in form, so we leave its development to you as Case Study Follow-Up Exercise 3.

Which modules should be functions and which should be coded inline? GetName should be a value-returning function; Evaluate Cholesterol, Evaluate BMI, and Evaluate Blood Pressure should be void functions. The question is whether the Evaluate Input and Print modules should be coded as separate functions. If we were coding this problem in a language that allowed us to embed a function within a function, good style would suggest that we make the Evaluate Input and Print modules separate functions. However, C++ does not. These modules would have to be coded at the same level as the functions that would call them. Thus

## Problem-Solving Case Study

they will be coded inline. Another reason for doing so is that Evaluate Cholesterol, Evaluate BMI, and Evaluate Blood Pressure are tightly knit with a clearly stated purpose and interface.

![](img/072322c3be4443731901ac3fb2a79d1a_466_0.png)

```cpp
// Profile Program
// This program inputs a name, weight, height, blood pressure
// readings, and cholesterol values. Appropriate health messages
// are written for each of the input values on file healthProfile.
//---------------------------------------------------------------
#include <fstream>
#include <iostream>
#include <string>
#include <iomanip>
using namespace std;
// Function prototypes
string Name();
// This function inputs a name and returns it in first,
// middle initial, and last order
void EvaluateCholesterol(ofstream& healthProfile, string name);
// This function inputs HDL (good cholesterol) and LDL (bad
// cholesterol) and prints out a health message based on their
// values on file healthProfile.
// Pre: Input file has been successfully opened
void EvaluateBMI(ofstream& healthProfile, string name);
// This function inputs weight in pounds and height in inches and
// calculates the body mass index (BMI), then prints a health message
// based on the BMI. Input is in English weights.
// Pre: Input file has been successfully opened
```

## Problem-Solving Case Study

```cpp
void EvaluateBloodPressure(ofstream& healthProfile, string name);
// This function gets blood pressure readings (systolic/diastolic)
// and prints out a health message based on their values
// on file healthProfile.
// Pre: Input file has been successfully opened
int main()
{
    // Declare and open the output file
    ofstream healthProfile;
    healthProfile.open("Profile");
    string name;
    name = Name();
    // Write patient's name on output file
    healthProfile << "Patient's name " << name << endl;
    // Evaluate the patient's statistics
    EvaluateCholesterol(healthProfile, name);
    EvaluateBMI(healthProfile, name);
    EvaluateBloodPressure(healthProfile, name);
    healthProfile << endl;
    healthProfile.close();
    return 0;
}
//**********************************************************************
```

```cpp
string Name()
// This function inputs a name and returns it in first,
// middle initial, and last order
{
    // Declare the patient's name
    string firstName;
    string lastName;
    char middleInitial;
    // Prompt for and enter the patient's name
    cout << "Enter the patient's first name: ";
    cin >> firstName;
    cout << "Enter the patient's last name: ";
    cin >> lastName;
    cout << "Enter the patient's middle initial: ";
    cin >> middleInitial;
    return firstName + ". " + middleInitial + ". " + lastName;
}
//**********************************************************************
```
