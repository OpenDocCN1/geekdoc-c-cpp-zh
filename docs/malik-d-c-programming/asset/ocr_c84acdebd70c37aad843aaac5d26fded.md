```
template <class inputItr, class outputItr, class unaryPredicate>
outputItr remove_copy_if(inputItr first1, inputItr last1,
outputItr destFirst,
unaryPredicate op);
```

The function remove_copy copies all of the elements in the range first1...last1-1, except the elements specified by value, into the sequence starting at the position destFirst. Similarly, the function remove_copy_if copies all of the elements in the range first1...last1-1, except for the elements for which op(element) is true, into the sequence starting at the position destFirst. Both of these functions return an outputItr, which points to the position after the last element copied.

The program in Example 21-19 shows how to use the functions remove, remove_if, remove_copy, and remove_copy_if.

# EXAMPLE 21-19

```
// STL Functions remove, remove_if, remove_copy, and
// remove_copy_if

#include <iostream>
#include <cctype>
#include <algorithm>
#include <iterator>
#include <vector>

using namespace std;

bool lessThanEqualTo50(int num);

int main()
{
 char cList[10] = {'A', 'a', 'A', 'B', 'A',
 'c', 'D', 'e', 'F', 'A'}; //Line 1

 vector<char> charList(cList, cList + 10); //Line 2
 vector<char>::iterator lastElem, newLastElem; //Line 3

 ostream_iterator<char> screen(cout, " "); //Line 4

 cout << "Line 6: Character list: "; //Line 5
 copy(charList.begin(), charList.end(), screen); //Line 6
 cout << endl;

 //remove
 lastElem = remove(charList.begin(),
 charList.end(), 'A'); //Line 8

 cout << "Line 9: Character list after "
 << "removing A: " //Line 9
```