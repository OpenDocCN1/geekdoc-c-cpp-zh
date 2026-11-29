```
// print each element:
for_each (coll.begin(), coll.end()),
        [] (const map<string,double>::value_type& elem) {
            cout << elem.first << ": " << elem.second << endl;
        }
    }
}
```

As you can see, for a map, for_each() is called twice : once to square each element and once to print each element. In the first call, the type of an element is declared explicitly; in the second call, value_type is used. In the first call, the element is passed by reference to be able to modify its value; in the second call, a constant reference is used to avoid unnecessary copies.

The program has the following output:
struppi: 138.533
tim: 98.01

# Using a Map as an Associative Array

The following example shows the use of a map as an associative array. The map is used as a stock chart. The elements of the map are pairs in which the key is the name of the stock and the value is its price.

```
// cont/map2.cpp
#include <map>
#include <string>
#include <iostream>
#include <iomanip>
using namespace std;

int main()
{
    // create map / associative array
    // - keys are strings
    // - values are floats
    typedef map<string,float> StringFloatMap;

    StringFloatMap stocks;        // create empty container

    // insert some elements
    stocks["BASF"] = 369.50;
    stocks["VW"] = 413.50;
    stocks["Daimler"] = 819.00;
    stocks["BMW"] = 834.00;
    stocks["Siemens"] = 842.20;
```