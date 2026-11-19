returns the argument that ap is pointing to and uses the typename to determine (i.e., with sizeof) how large a step to take to find the next argument. The macro va_end(ap)

must be called after all the unnamed arguments have been processed. It cleans up the stack of unnamed arguments and ensures that the program will behave properly after the function has terminated.

Example 5.20 shows how to use these features.

```
EXAMPLE 5.20 src/ellipsis/ellipsis.cpp

#include <cstdarg>
#include <iostream>
using namespace std;

double mean(int n ...) {
    va_list ap;
    double sum(0);
    int count(n);
    va_start(ap, n);
    for (int i = 0; i < count; ++i) {
        sum += va_arg(ap, double);
    }
    va_end(ap);
    return sum / count;
}

int main() {
    cout << mean(4, 11.3, 22.5, 33.7, 44.9) << endl;
    cout << mean(5, 13.4, 22.5, 123.45, 421.33, 525.353) << endl;
}
```

+   1. First parameter is number of args.
+   2. Sequentially points to each unnamed arg.
+   3. Now, ap points to first unnamed arg.
+   4. Clean up before returning.