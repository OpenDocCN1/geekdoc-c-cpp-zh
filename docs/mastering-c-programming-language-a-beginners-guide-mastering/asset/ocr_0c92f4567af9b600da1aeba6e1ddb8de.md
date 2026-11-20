# Source Code:

```
#include <iostream>
using namespace std;
class test {
public:
int y, z;
test()
{
y = 8;
z = 11;
}
};
int main()
{
test a;
cout <<"the sum is: "<< a.y+a.z;
return 1;
}
```

# Output:

19

# Parameterized Constructor

The passing of parameters to the constructor is conceivable. This is done to introduce the worth of utilizing these passed boundaries. This kind of constructor is known as a Parameterized constructor.

The constructor is characterized as follows:

```
test(int x2)
{
x = x2;
}
```