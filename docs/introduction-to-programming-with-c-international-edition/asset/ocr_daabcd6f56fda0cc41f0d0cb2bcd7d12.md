```
#include <iostream>
using namespace std;
void f(int i, int num)
{
    for (int j = 1; j <= i; j++)
    {
        cout << num << " ";
        num *= 2;
    }
    cout << endl;
}
int main()
{
    int i = 1;
    while (i <= 6)
    {
        f(i, 2);
        i++;
    }
    return 0;
}
```

```
#include <iostream>
using namespace std;
void f(int& i, int num)
{
    for (int j = 1; j <= i; j++)
    {
        cout << num << " ";
        num *= 2;
    }
    cout << endl;
}
int main()
{
    int i = 1;
    while (i <= 6)
    {
        f(i, 2);
        i++;
    }
    return 0;
}
```

# 6.23 A student wrote the following function to find the minimum and maximum number between two values a and b. What is wrong in the program?

```
#include <iostream>
using namespace std;
void minMax(double a, double b, double min, double max)
{
    if (a < b)
    {
        min = a;
        max = b;
    }
    else
    {
        min = b;
        max = a;
    }
}
int main()
{
    double a = 5, b = 6, min, max;
    minMax(a, b, min, max);
    cout << "min is " << min << " and max is " << max << endl;
    return 0;
}
```