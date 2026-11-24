is, getline reads and stores an entire input line, embedded blanks and all. Note that with getline, the newline character is consumed (but is not stored into the string variable). Given the code segment

```
```cpp
string inputStr;
getline(cin, inputStr);
```
```

and the input line

the result of the call to getline is that all 17 characters on the input line (including blanks) are stored into inputStr, and the reading marker is positioned at the beginning of the next input line.

The following table summarizes the differences between the >> operator and the getline function when reading string data into string variables.

| Statement | Skips Leading Whitespace? | Stops Reading When? |
| :--- | :--- | :--- |
| `cin >> inputStr;` | Yes | When a trailing whitespace character is encountered (which is not consumed) |
| `getline(cin, inputStr);` | No | When `\n` is encountered (which is consumed) |

The following program demonstrates the use of getline and cin.

```
```cpp
// This program demonstrates the use of cin and
// getline combined.
/////////////////////////////////////////////////////////
#include <iostream>
#include <string>
using namespace std;

int main()
{
   int partNumber;
   int quantity;
   float unitPrice;
   float totalPrice;
   string title;

   getline(cin, title);
   cin >> partNumber;
   cin >> quantity;
   cin >> unitPrice;
   totalPrice = quantity * unitPrice;
   cout << "Title <" << title << ">\n";
   cout << "partNumber <" << quantity << " *"
   cout << "unitPrice <" << unitPrice << endl;
   cout << "totalPrice <" << totalPrice << endl;

   return 0;
}
```
```