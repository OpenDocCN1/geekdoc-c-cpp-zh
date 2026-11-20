```
```cpp
int main()
{
    int base;
    int exp;

    cout << "Enter a base value: ";
    cin >> base;
    cout << "Enter an exponent: ";
    cin >> exp;
    exponent( exp, base );
}
Sample Code 47: practice1.cpp
```
```

# Problem 2: Trouble adding numbers

```
```cpp
#include <iostream>

using namespace std;

int sumValues ( int *values, int n )
{
    int sum;
    for ( int i = 0; i <= n; i++ )
    {
        sum += values[ i ];
    }
    return sum;
}

int main()
{
    int size;
    cout << "Enter a size: ";
    cin >> size;
    int *values = new int[ size ];
    int i;
    while ( i < size )
    {
        cout << "Enter value to add: ";
        cin >> values[ ++i ];
    }
    cout << "Total sum is: " << sumValues( values, size );
}
Sample Code 48: practice2.cpp
```
```

# Problem 3: Bugs with Fibonacci

```
```cpp
#include <iostream>

using namespace std;

int fibonacci ( int n )
{
    if ( n == 0 )
```
```

57 If you aren't familiar with the Fibonacci sequence, you may find this webpage useful: http://en.wikipedia.org/wiki/Fibonacci_number