+   3. Determine the value of each of the following expressions. (For decimal numbers, round your answer to two decimal places.) (1)
+   a. abs(-25) b. fabs(-56.38) c. fabs(13.00) d. pow(3.0, 2)
+   e. pow(6.2, 1.5) f. sqrt(34.56) g. sqrt(144.0)
+   h. sqrt(49.00) * pow(6.0, 3.0) / abs(-3) i. floor(13.45)
+   j. ceil(6.5) k. floor(5.89) + ceil(5.89)
+   l. floor(-5.89) + ceil(-2.31)
+   m. floor(-2.3) - ceil(81.2) n. pow(-3.0, 5.0)
+   o. pow(3.0, -5.0) p. pow(4.2, 1/5.0)

+   4. Using the functions described in Table 6-1, write each of the following as a C++ expression. (The expression in (e) denotes the absolute value of x + 2y - 3.) (1)
+   a. 8.50^{-3/2} b. \sqrt{3x^2 - y} c. (w+u)^{z*x} d. \frac{-b + \sqrt{b^2 - 4ac}}{2a} e. |x + 2y - 3|

5. Consider the following function definition:

```
int func(int x, double y, char u, string name)
{
   //function body
}
```

Which of the following are correct function prototypes of the function func? (4, 6)

+   a. int func(x, y, u, name);
+   b. int func(int s, double k, char ch, string name);
+   c. int func(int, double, char, string);
+   d. func(int, double, char, string)

6. Consider the following program: (1)

```
#include <iostream>
#include <cmath>
#include <iomanip>
using namespace std;
int main()
{
   int num1;
   int num2;
   cout << fixed << showpoint << setprecision(2);
   cout << "Enter two integers: ";
   cin >> num1 >> num2;
   cout << endl;
}
```