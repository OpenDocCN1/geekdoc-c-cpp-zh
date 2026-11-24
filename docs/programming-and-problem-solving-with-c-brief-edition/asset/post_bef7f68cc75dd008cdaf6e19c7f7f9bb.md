
## Stubs and Drivers

Suppose you were given the code for a module and your job was to test it. How would you test a single module by itself? First, it must be called by something (unless it is main). Second, it may have calls to other modules that aren’t available to you. To test the module, you must fill in these missing links.

When a module contains calls to other modules, we can write dummy functions called stubs to satisfy those calls.

![](img/2f70687b46b1c97cd2f65c31b526af4b_477_0.png)

A stub usually consists of an output statement that prints a message such as “Function such-and-such just got called.” Even though the stub is a dummy, it allows us to determine whether the function is called at the right time by main or another function.

A stub also can be used to print the set of values that are passed to it; this output tells us whether the module being tested is supplying the correct information. Sometimes a stub assigns new values to its reference parameters to simulate data being read or results being computed to give the calling module something with which to keep working. Because we can choose the values that are returned by the stub, we have better control over the conditions of the test run.

Here is a stub that simulates the Name function in the Profile program by returning an arbitrarily chosen string:

![](img/2f70687b46b1c97cd2f65c31b526af4b_477_1.png)

This stub is simpler than the function it simulates, which is typical because the object of using a stub is to provide a simple, predictable environment for testing a module.

In addition to supplying a stub for each call within the module, you must provide a dummy program—a driver—to call the module itself. A driver program contains the bare minimum of code required to call the module being tested.

By surrounding a module with a driver and stubs, you gain complete control of the conditions under which it executes. This allows us to test different situations and combinations that may reveal errors. You write a test plan for a module, and then a driver implements that test plan.

Here is a test plan and a driver for the EvaluateCholesterol function in the Profile program. This test plan is based on the interpretation guidelines used to write the function. Each category is taken once. Case Study Follow-Up Exercise 1 asks you to determine if this test plan is sufficient.

## Test Plan for EvaluateCholesterol Function

| Reason for Test | Input | Expected Output | Observed |
| :--- | :--- | :--- | :--- |
| HDL too low | 39, 99 | HDL is too low<br>LDL is optimal<br>Ratio of HDL to LDL is good | |
| HDL is okay | 59, 99 | HDL is okay<br>LDL is optimal<br>Ratio of HDL to LDL is good | |
| HDL is excellent | 69, 99 | HDL is excellent<br>LDL is optimal<br>Ratio of HDL to LDL is good | |
| LDL is optimal | 39, 99 | HDL is too low<br>LDL is optimal<br>Ratio of HDL to LDL is good | |
| LDL is near optimal | 39, 129 | HDL is too low<br>LDL is near optimal<br>Ratio of HDL to LDL is good | |
| LDL is borderline | 39, 159 | HDL is too low<br>LDL is borderline high<br>Ratio of HDL to LDL is not good | |
| LDL is high | 39, 189 | HDL is too low<br>LDL is high<br>Ratio of HDL to LDL is not good | |
| LDL is very high | 39, 195 | HDL is too low<br>LDL is very high<br>Ratio of HDL to LDL is not good | |

```
// **********************************************************
// This program provides an environment for testing the
// EvaluateCholesterol function in isolation from program Profile.
// **********************************************************
#include <iostream>
#include <fstream>
#include <iomanip>
using namespace std;
void EvaluateCholesterol(ofstream&, string);
```

```
int main()
{
    ofstream healthProfile;
    healthProfile.open("Profile");
    string name = "John J. Smith";
    for (int test = 1; test < 8; test++)
        EvaluateCholesterol(healthProfile, name);
    healthProfile.close();
    return 0;
}
```

////////////////////////////////////////

```
void EvaluateCholesterol(ofstream& healthProfile, string name)
// This function inputs HDL (good cholesterol) and LDL (bad
// cholesterol) and prints out a health message based on their
// values on file healthProfile.
// Pre: Input file has been successfully opened
{
    int HDL;
    int LDL;

    // Prompt for and enter HDL and LDL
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
}
```

```
if (ratio > 0.3) {
    healthProfile << " Ratio of HDL to LDL is good"
    << endl;
}
else {
    healthProfile << " Ratio of HDL to LDL is not good"
    << endl;
}
```

The driver calls the function eight times, which allows the points in the If statements to be executed. Here are the input and the output for this code:

### Input

```
Enter HDL for John J. Smith: 39
Enter LDL for John J. Smith: 99
Enter HDL for John J. Smith: 59
Enter LDL for John J. Smith: 99
Enter HDL for John J. Smith: 99
Enter LDL for John J. Smith: 99
Enter HDL for John J. Smith: 99
Enter LDL for John J. Smith: 99
Enter HDL for John J. Smith: 39
Enter LDL for John J. Smith: 39
Enter HDL for John J. Smith: 129
Enter LDL for John J. Smith: 39
Enter HDL for John J. Smith: 159
Enter LDL for John J. Smith: 39
Enter HDL for John J. Smith: 39
Enter LDL for John J. Smith: 189
Enter HDL for John J. Smith: 39
Enter LDL for John J. Smith: 39
Enter HDL for John J. Smith: 195
```

### Output

```
Cholesterol Profile
HDL: 39 LDL: 99
Ratio: 0.3939
HDL is too low
LDL is optimal
Ratio of HDL to LDL is good
Cholesterol Profile
HDL: 59 LDL: 99
Ratio: 0.5960
HDL is okay
LDL is optimal
Ratio of HDL to LDL is good
Cholesterol Profile
HDL: 69 LDL: 99
Ratio: 0.6970
HDL is excellent
LDL is optimal
Ratio of HDL to LDL is good
Cholesterol Profile
HDL: 39 LDL: 99
Ratio: 0.3939
HDL is too low
LDL is optimal
Ratio of HDL to LDL is good
Cholesterol Profile
HDL: 39 LDL: 129
Ratio: 0.3023
HDL is too low
LDL is near optimal
Ratio of HDL to LDL is good
Cholesterol Profile
HDL: 39 LDL: 159
Ratio: 0.2453
HDL is too low
LDL is borderline high
Ratio of HDL to LDL is not good
Cholesterol Profile
HDL: 39 LDL: 189
Ratio: 0.2063
HDL is too low
LDL is high
Ratio of HDL to LDL is not good
Cholesterol Profile
HDL: 39 LDL: 195
Ratio: 0.2000
HDL is too low
LDL is very high
Ratio of HDL to LDL is not good
```

Stubs and drivers are important tools in a team programming environment. With this approach, the programmers develop the overall design and the interfaces between the modules. Each programmer then designs and codes one or more of the modules and uses drivers and stubs to test the code. When all of the modules have been coded and tested, they are assembled into what should be a working program.

For team programming to succeed, it is essential that all of the module interfaces be defined explicitly and that the coded modules adhere strictly to the specifications for those interfaces. Obviously, global variable references must be carefully avoided in a team-programming situation because it is impossible for each person to know how the rest of the team is using every variable.

## Testing and Debugging Hints

- 1. Make sure that variables used as arguments to a function are declared in the block where the function call is made.

- 2. Carefully define the precondition, postcondition, and parameter list to eliminate side effects. Variables used only in a function should be declared as local variables. *Do not* use global variables in your programs. (Exception: It is acceptable to reference `cin` and `cout` globally.)
