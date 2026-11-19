the full method definition for the operator() overload shows, the value provided by the assignment in the user code for an out-of-bounds array element is overridden by the assignment of -INT_MAX in the body of the method.

For retrievals, if the supplied index is within the range of the array, the operator() overload returns the value retained in the indicated array element. If the index is outside the range of the array, the method returns the value retained in the boundary element.

```
#include <iostream>
#include <cstddef>
using namespace std;

enum { ARRAYSIZE = 4 };

class ARRAY {
private:
    int elem[5];
    int x_ext;
public:
    ARRAY ();
    int& operator() (int);
};

ARRAY::ARRAY ()
{
    elem[0] = elem[1] = elem[2] = elem[3] = 0;
    elem[ARRAYSIZE] = -INT_MAX;
    x_ext = ARRAYSIZE+1;
}

int& ARRAY::operator() (int m)
{
    if (m < 0 || m > x_ext)
    {
        cout << "Array element " << m << " out of bounds." << endl;
        elem[ARRAYSIZE] = -INT_MAX;
        return elem[ARRAYSIZE];
    }
    else
        return elem [m];
}

int main ()
{
    ARRAY A;
    int i;
    for (i = 0; i < ARRAYSIZE; i++)
        A(i) = i * i;
}
```