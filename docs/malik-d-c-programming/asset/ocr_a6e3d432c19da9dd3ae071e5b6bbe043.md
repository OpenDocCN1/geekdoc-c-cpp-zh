```
template <class forwardItr, class Type>
void fill(forwardItr first, forwardItr last, const Type& value);
```

```
template <class forwardItr, class Size, class Type>
void fill_n(forwardItr first, size n, const Type& value);
```

The first two parameters of the function fill are forward iterators specifying the starting and ending positions of the container; the third parameter is the filling element. The first parameter of the function fill_n is a forward iterator that specifies the starting position of the container, the second parameter specifies the number of elements to be filled, and the third parameter specifies the filling element. The program in Example 21-15 illustrates how to use these functions.

# EXAMPLE 21-15

```
//STL functions fill and fill_n
#include <iostream>
#include <algorithm>
#include <iterator>
#include <vector>
using namespace std;
int main()
{
    vector<int> vecList(8);
    ostream_iterator<int> screen(cout, " "); //Line 1
    fill(vecList.begin(), vecList.end(), 2); //Line 2
    cout << "Line 4: After filling vecList "
         << "with 2s: "; //Line 4
    copy(vecList.begin(), vecList.end(), screen); //Line 5
    cout << endl; //Line 6
    fill_n(vecList.begin(), 3, 5); //Line 7
    cout << "Line 8: After filling the first three "
         << "elements with 5s: "; //Line 8
    cout << endl << " "; //Line 9
    copy(vecList.begin(), vecList.end(), screen); //Line 10
    cout << endl;
    return 0;
}
```

# Sample Run:

Line 4: After filling vecList with 2s: 2 2 2 2 2 2 2 2
Line 8: After filling first three elements with 5s:
5 5 5 2 2 2 2 2