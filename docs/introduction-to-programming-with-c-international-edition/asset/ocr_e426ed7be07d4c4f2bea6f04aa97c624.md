```
printCircle(myCircle);
return 0;
}
```

The area of the circle of 5 is 78.5397

![](bbox=[0.75, 0.16, 0.8, 0.19])

A reference parameter of the `Circle` type is declared in the `printCircle` function (line 5). The `main` function creates a `Circle` object `myCircle` (line 13) and passes the reference of the object to the `printCircle` function (line 14). So the object `c` in the `printCircle` function is essentially an alias of the object `myCircle` in the main function, as shown in Figure 10.9b.

Though you can pass an object to a function by value or by reference, passing by reference is preferred, because it takes time and additional memory space to pass by value.

# 10.8 Why is passing by reference preferred for passing an object to a function?

# 10.9 What is the printout of the following code?

```
#include <iostream>
using namespace std;

class Count
{
public:
    int count;
    Count(int c)
    {
        count = c;
    }
    Count()
    {
        count = 0;
    }
};

void increment(Count c, int times)
{
    c.count++;
    times++;
}

int main()
{
    Count myCount;
    int times = 0;
    for (int i = 0; i < 100; i++)
        increment(myCount, times);

    cout << "myCount.count is " << myCount.count;
    cout << " times is " << times;
    return 0;
}
```

![](bbox=[0.75, 0.35, 0.82, 0.38])