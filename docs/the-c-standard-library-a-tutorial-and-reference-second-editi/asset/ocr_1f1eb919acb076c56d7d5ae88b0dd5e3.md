Here, we use the search() algorithm to check whether sub is a substring in s, when case sensitivity doesn't matter. With

```
bind(equal_to<char>()),
     bind(myToupper, _1),
     bind(myToupper, _2)));
```

we create a function object calling:

```
myTouper(param1) == myTouper(param2)
```

where myTouper is our own convenience function to convert the characters of the strings into uppercase (see Section 16.4.4, page 891, for details).

Note that bind() internally copies passed arguments. To let the function object use a reference to a passed argument, use ref() or cref() (see Section 5.4.3, page 132). For example:

```
void incr (int& i)
{
    ++i;
}
```

```
int i=0;
bind(incr, i)();          // increments a copy of i, no effect for i
bind(incr, ref(i))();     // increments i
```

# Calling Member Functions

The following program demonstrates how bind() can be used to call member functions (see Section 10.3.3, page 503, for a version with lambdas):

```
// fo/bind2.cpp
#include <functional>
#include <algorithm>
#include <vector>
#include <iostream>
#include <string>
using namespace std;
using namespace std::placeholders;

class Person {
private:
    string name;
public:
    Person (const string& n) : name(n) {
    }
    void print () const {
        cout << name << endl;
    }
}
```