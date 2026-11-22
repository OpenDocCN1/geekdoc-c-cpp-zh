```
cout << "Sum of integers = " << a.sum(b) << "\n";
cout << "Sum of reals = " << r.sum(s) << "\n";
return 0;
}
```

# Input-Output:

Sum of integers = 13
Sum of float numbers = 13.1

# Explanation

In Program 21.7, the class scalar includes the prototypes of the constructors and the member function sum() and they are defined outside the class as function templates. Note that each member function is defined as a normal function template with scalar<T> :: just before the function name in their header, which is to indicate that the functions belong to the class scalar.

# Program 21.8 To Illustrate Member Function Templates

```
#include <iostream.h>
template<class T>
class vector
{
private:
T a[5];
public:
vector();
vector(T b[]);
void display();
};
template<class T>
vector <T> :: vector()
{
for(int i = 0; i<5; i++)
a[i] = 0;
}
template<class T>
vector <T> :: vector(T b[])
{
for(int i = 0; i<5; i++)
a[i] = b[i];
}
template<class T>
void vector <T> :: display()
```