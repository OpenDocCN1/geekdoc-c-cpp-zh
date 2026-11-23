# SELF-TEST EXERCISES

12. What is the output of the following program?

```
#include <iostream>
using namespace std;
int mystery(int n);
//Precondition: n >= 1.
int main()
{
    cout << mystery(3);
    return 0;
}
int mystery(int n)
{
    if (n < 1)
        return 1;
    else
        return ( mystery(n - 1) + n );
}
```

13. What is the output of the following program? What well-known mathematical function is rose?

```
#include <iostream>
using namespace std;
int rose(int n);
//Precondition: n >= 0.
int main()
{
    cout << rose(4);
    return 0;
}
int rose(int n)
{
    if (n <= 0)
        return 1;
    else
        return ( rose(n - 1) * n );
}
```

14. Redefine the function power so that it also works for negative exponents. In order to do this, you will also have to change the type of the value returned to double. The function declaration and header comment for the redefined version of power is as follows:

```
double power(int x, int n);
```