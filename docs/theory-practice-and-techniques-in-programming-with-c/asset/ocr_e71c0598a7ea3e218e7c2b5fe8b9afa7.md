In this example, resetValue( ) has been marked as a const member function, but it attempts to change m_value. This will cause a compiler error.

Note that constructors cannot be marked as const. This is because constructors need to be able to initialize their member variables, and a const constructor would not be able to do so. Consequently, the language disallows const constructors.

It’s worth noting that a const object is not required to initialize its member variables (that is, it’s legal for a const class object to call a constructor that initializes all, some, or none of the member variables).

# Example

```
```cpp
#include<iostream>
using namespace std;

class Test {
    int value;
public:
    Test(int v = 0) {value = v;}

    // We get compiler error if we add a line like “value = 100;”
    // in this function.
    int getValue( ) const {return value;}
};

int main( ) {
    Test t(20);
    cout<<t.getValue( );
    return 0;
}
```
```