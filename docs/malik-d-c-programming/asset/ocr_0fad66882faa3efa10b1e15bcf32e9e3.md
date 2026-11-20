vecList.begin(), which is the first element of vecList, and the number of elements to be filled is 3, given by the second parameter of generate_n (see Line 7). The statement in Line 9 outputs the elements of vecList.

# The Functions find, find_if, find_end, and find_first_of

The functions find, find_if, find_end, and find_first_of are used to find the elements in a given range. These functions are defined in the header file algorithm. The prototypes of the functions find and find_if are:

```
template <class inputItr, class size, class Type>
inputItr find(inputItr first, inputItr last,
       const Type& searchValue);
```

```
template <class inputItr, class unaryPredicate>
inputItr find_if(inputItr first, inputItr last, unaryPredicate op);
```

The function find searches the range of elements first...last-1 for the element searchValue. If searchValue is found in the range, the function returns the position in the range where searchValue is found; otherwise, it returns last. The function find_if searches the range of elements first...last-1 for the element for which op (rangeElement) is true. If an element satisfying op (rangeElement) is true is found, it returns the position in the given range where such an element is found; otherwise, it returns last.

The program in Example 21-17 illustrates how to use the functions find and find_if.

# EXAMPLE 21-17

```
//STL Functions find and find_if
#include <iostream>
#include <cctype>
#include <algorithm>
#include <iterator>
#include <vector>

using namespace std;

int main()
{
   char clist[10] = {'a', 'i', 'C', 'd', 'e',
                     'f', 'o', 'H', 'u', 'j'};   //Line 1

   vector<char> charList(clist, clist + 10);   //Line 2
```