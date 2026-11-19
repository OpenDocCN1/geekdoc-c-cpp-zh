| index | 2 | 3 | 4 | 10 | 20 | 30 | 40 | 50 |
|---|---|---|---|---|---|---|---|---|
| # of calls | 3 | 5 | 9 | 177 | 21891 | 2,692,537 | 331,160,281 | 2,075,316,483 |

# Pedagogical Note

The recursive implementation of the fib function is very simple and straightforward, but not efficient. See Programming Exercise 17.2 for an efficient solution using loops. The recursive fib function is a good example to demonstrate how to write recursive functions, though it is not practical.

+   17.7 How many times is the fib function in Listing 17.2 invoked for fib(6)?
+   17.8 Show the output of the following two programs:

```
#include <iostream>
using namespace std;

void f(int n)
{
    if (n > 0)
    {
        cout << n << " ";
        f(n - 1);
    }
}

int main()
{
    f(5);

    return 0;
}
```

```
#include <iostream>
using namespace std;

void f(int n)
{
    if (n > 0)
    {
        f(n - 1);
        cout << n << " ";
    }
}

int main()
{
    f(5);

    return 0;
}
```

# 17.9 What is wrong in the following function?

```
#include <iostream>
using namespace std;

void f(double n)
{
    if (n != 0)
    {
        cout << n;
        cout << f(n / 10);
    }
}

int main()
{
    f(1234567);

    return 0;
}
```