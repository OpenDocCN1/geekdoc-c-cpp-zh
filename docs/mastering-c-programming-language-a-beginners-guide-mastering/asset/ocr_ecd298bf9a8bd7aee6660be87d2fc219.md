# Example:

```
// C++ code to demonstrate the working
// of
// copy() and swap()
#include<iostream>
#include<string> // for string class
using namespace std;
int main()
{
    // Initializing 1st string
    string str1 = " everyone is for
college ";
    // Declaring 2nd string
    string str2 = "everyone rocks";
    // Declaring character array
    char ch[80];
    // using copy() to copy elements
    into char array
    // copies "everyone"
    str1.copy(ch,13,0);
    // Displaying char array
    cout << "The new copied character
array is : ";
    cout << ch << endl << endl;
    // Displaying strings before
    swapping
    cout << "The 1st string before
swapping is : ",
```