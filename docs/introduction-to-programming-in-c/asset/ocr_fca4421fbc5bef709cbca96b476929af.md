In this example, the descent continues directly until the base case is reached. The base case occurs when the current value passed to the function is either 1 or 0. Thereafter, the recursive ascent handles the addition of the values returned from the two recursive calls on each particular level. The program code in the example indicates that if a value of 0 is entered at the user prompt, no actual computations are done, and the result of 0 is given immediately for the computation. This answer is considered to be the 0th answer.

Thereafter, the Fibonacci function is called to evaluate Fibonacci values for the integers 1 and higher. This computation is done in an iterative loop, which calculates each Fibonacci value in succession.

```
#include <iostream>
#include <cstdlib>
using namespace std;

int fibonacci (int);

int main ( )
{
int ino, ct = 0;
cout << "Enter an integer number followed by <Enter>: ";
cin >> ino;
if (cin.good() && ino <=40 && ino > -1) {
cout << "Fibonacci numbers are 0 ";
if (ino > 0)
for (int i = 0; i < ino ; i++)
cout << fibonacci (i) << " ";
}
else
cout << "Invalid input value";
cout << endl;
cout << "Program terminating" << endl;
system("PAUSE");
return EXIT_SUCCESS;
}
int fibonacci (int x) {
if ( x > 1 )
return (fibonacci (x - 2) + fibonacci (x - 1));
```