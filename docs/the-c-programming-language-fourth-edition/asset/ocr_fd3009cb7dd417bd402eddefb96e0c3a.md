```
private:
double* elem; // elem points to an array of sz doubles
int sz;
};
```

This declaration would be placed in a file Vector.h, and users will include that file, called a header file, to access that interface. For example:

```
// user.cpp:
#include "Vector.h"
// get Vector's interface
#include <cmath>
// get the the standard-librar y math function interface including sqrt() using namespace std;
// make std members visible (§2.4.2)
```

# Section 2.4.1

# Separate Compilation

53

```
double sqrt_sum(Vector& v)
{
double sum = 0;
for (int i=0; i!=v.siz e(); ++i)
sum+=sqrt(v[i]);
```