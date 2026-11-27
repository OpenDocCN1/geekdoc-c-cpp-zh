# 6.7 Write a function prototype for the timesTen function you wrote in question 6.6.

# 6.8 What is the output of the following program?

```
#include <iostream>
using namespace std;
void showTwice(int val); // Function prototype
int main()
{
   int num;
   for (num = 0; num < 10; num++)
      showTwice(num);
   return 0;
}
// Definition of function showTwice
void showTwice(int val)
{
   cout << val * 2 << " " << val * 2 << endl;
}
```

# 6.9 What is the output of the following program?

```
#include <iostream>
using namespace std;
void findArea(int, int); // Function prototype
int main()
{
   int x = 0,
       y = 0;
   cout << "Enter two integers: ";
   cin >> x >> y;
   findArea(x, y);
   return 0;
}
void findArea(int a, int b)
{
   cout << "a = " << a << " b = " << b << endl;
   cout << "a * b = " << a * b << endl;
}
```

6.10 The following program skeleton asks for the number of hours you've worked and your hourly pay rate. It then calculates and displays your pay. The function