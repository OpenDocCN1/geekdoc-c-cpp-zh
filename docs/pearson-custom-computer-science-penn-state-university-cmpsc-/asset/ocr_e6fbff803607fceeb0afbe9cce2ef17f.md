# Checkpoint

5 Indicate which of the following is the function prototype, the function header, and the function call:

```
void showNum(double num)
void showNum(double);
showNum(45.67);
```

6 Write a function named timesTen. The function should have an integer parameter named number. When timesTen is called, it should display the product of number times ten. (Note: just write the function. Do not write a complete program.)

7 Write a function prototype for the timesTen function you wrote in Question 6.

8 What is the output of the following program?

```
#include <iostream>
using namespace std;
void showDouble(int); // Function prototype
int main()
{
   int num;
   for (num = 0; num < 10; num++)
      showDouble(num);
   return 0;
}
// Definition of function showDouble.
void showDouble(int value)
{
   cout << value << "\t" << (value * 2) << endl;
}
```

9 What is the output of the following program?

```
#include <iostream>
using namespace std;
void func(double, int); // Function prototype
int main()
{
   int x = 0;
   double y = 1.5;
   cout << x << " " << y << endl;
   func(y, x);
   cout << x << " " << y << endl;
   return 0;
}
```