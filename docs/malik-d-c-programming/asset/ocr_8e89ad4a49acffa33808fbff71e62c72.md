+   b. cin >> y >> x >> name;
+      cout << < x << " << " << y << " << " << name << endl;
+   c. cin >> x >> y >> name;
+      cout << < x << " << " << y << " << " << name << endl;

+   6. Suppose that x and y are int variables, z is a double variable, and ch is a char variable. Suppose the input statement is:
+   cin >> x >> y >> ch >> z;
+   
+   What values, if any, are stored in x, y, z, and ch if the input is: (2)
+   
+   a. 35 62.78
+   b. 86 32A 92.6
+   c. 12 .45A 32

+   7. Which header file must be included to use the function pow? (3)
+   8. Which header file must be included to use the function sqrt? (3)
+   9. Which header file must be included to use the function setprecision? (7)
+   10. Which header file must be included to use the manipulators fixed and showpoint? (7)
+   11. Which header file must be included to use the function setw? (7)

+   12. What is the output of the following program? (2, 3, 6, 8)

```
#include <iostream>
#include <cmath>
#include <string>
#include <iomanip>

using namespace std;

int main()
{
   double first, second;
   int temp;
   string message;

   first = 2.5;
   second = 4.0;

   cout << fixed << showpoint << setprecision(2);

   cout << (pow(first, second)) << endl;
   cout << (pow(second, first)) << endl;

   temp = static_cast<int>(pow(second, 1.5));
   cout << temp << endl;

   cout << sqrt(56.25) << endl;
```