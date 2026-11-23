is illustrated in Display 5.13. We have also commented out the original line of code by placing // at the beginning of the line. This tells the compiler to ignore the original line of code but still leave it in the program for our reference. If we ever wish to restore the code, we simply remove the // instead of having to type the line in again if it was deleted.

By examining the result of the cout statements we have now identified the precise location of the bug. In this case, the conversion factor is not computed correctly. Since we are setting the conversion factor to 5 / 9,

# DISPLAY 5.13 Debugging with cout Statements

```
1 #include <iostream>
2 
3 using namespace std;
4 
5 int main()
6 {
7     double fahrenheit;
8     double celsius;
9 
10    cout << "Enter temperature in Fahrenheit." << endl;
11    cin >> fahrenheit;
12 
13    // Comment out original line of code but leave it
14    // in the program for your reference
15    // celsius = (5 / 9) * (fahrenheit - 32);
16 
17    // Add cout statements to verify (5 / 9) and (fahrenheit - 32)
18    // are computed correctly
19    double conversionFactor = 5 / 9;
20    double tempFahrenheit = (fahrenheit - 32);
21 
22    cout << "fahrenheit - 32 = " << tempFahrenheit << endl;
23    cout << "conversionFactor = " << conversionFactor << endl;
24    celsius = conversionFactor * tempFahrenheit;
25    cout << "Temperature in Celsius is " << celsius << endl;
26 
27    return 0;
28 }
```

# Sample Dialogue

Enter temperature in Fahrenheit.
100
fahrenheit - 32 = 68
conversionFactor = 0
Temperature in Celsius is 0