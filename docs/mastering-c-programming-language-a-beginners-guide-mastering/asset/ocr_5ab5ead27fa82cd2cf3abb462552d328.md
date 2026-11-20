# # String Operations Include Functions for Input

+   - **getline()**: This function stores a stream of characters entered by the user in object memory.
+   - **push back()**: Use this method to insert a character at the end of a string.
+   - **pop back()**: This method was introduced in C++11(for strings) and is used to remove the final character from the string.

# ## Example:

```
```cpp
// C++ code to demonstrate the working of
// getline(), push_back() and
// pop_back()

#include<iostream>
#include<string>
using namespace std;
int main()
{
    // Declaring string
    string str;

    // Taking string input using
    // getline()
    // "helloeveryone" in giving output
    getline(cin, str);

    // Displaying string
    cout << "The initial string is : ";
    cout << str << endl;
```
```