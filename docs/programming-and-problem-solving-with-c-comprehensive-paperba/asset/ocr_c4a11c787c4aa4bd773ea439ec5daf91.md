# Problem-Solving Case Study:

# MODULE STRUCTURE CHART

![](bbox=[0.165, 0.135, 0.78, 0.26])

```
// ***** Program
// BMI Program
// This program calculates the body mass index (BMI) given a weight
// in pounds and a height in inches and prints a health message
// based on the BMI. Input in English measures.
// ****************************************************************

#include <iostream>

using namespace std;

int main()
{
   const int BMI_CONSTANT = 703; // Constant in nonmetric formula
   float weight;                 // Weight in pounds
   float height;                 // Height in inches
   float bodyMassIndex;          // Appropriate BMI
   bool dataAreOK;               // True if data are nonnegative

   // Prompt for and input weight and height
   cout << "Enter your weight in pounds. " << endl;
   cin >> weight;
   cout << "Enter your height in inches. " << endl;
   cin >> height;

   // Test data
   if (weight < 0 || height < 0)
      dataAreOK = false;
   else
      dataAreOK = true;

   if ( dataAreOK)
   {
      // Calculate body mass index
      bodyMassIndex = weight * BMI_CONSTANT / (height * height);

      // Print message indicating status
      cout << "Your body mass index is " << bodyMassIndex
           << ". " << endl;
      cout << "Interpretation and instructions. " << endl;
   }
```