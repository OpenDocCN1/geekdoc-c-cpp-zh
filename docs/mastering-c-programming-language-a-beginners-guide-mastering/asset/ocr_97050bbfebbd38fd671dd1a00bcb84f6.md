# Iterator Methods

+   * begin(): This method returns an iterator to the first character in the string.
+   * end(): Returns an iterator to the end of the string.
+   * rbegin(): This method returns a reverse iterator that points to the string’s end.
+   * rend(): This method produces a reverse iterator that points to the start of the string.

# Example:

```
```cpp
// C++ code to demonstrate the working of
// begin(), end(), rbegin(), rend()

#include<iostream>
#include<string> // for string class
using namespace std;

int main()
{
    // Initializing string`
    string str = "helloeveryone";

    // Declaring iterator
    std::string::iterator it;

    // Declaring reverse iterator
    std::string::reverse_iterator it1;

    // Displaying string
```
```