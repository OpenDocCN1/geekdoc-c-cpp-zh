# Example of All Merging Algorithms

The following example compares the various algorithms that combine elements of two sorted source ranges, demonstrating how they work and differ:

```
// algo/sorted1.cpp

#include "algostuff.hpp"
using namespace std;

int main()
{
    vector<int> c1 = { 1, 2, 2, 4, 6, 7, 7, 9 };
    deque<int> c2 = { 2, 2, 2, 3, 6, 6, 8, 9 };

    // print source ranges
    cout << "c1: ";
    copy (c1.cbegin(), c1.cend(),
          ostream_iterator<int>(cout, " "));
    cout << endl;
    cout << "c2: ";
    copy (c2.cbegin(), c2.cend(),
          ostream_iterator<int>(cout, " "));
    cout << '\n' << endl;

    // sum the ranges by using merge()
    cout << "merge(): ";
    merge (c1.begin(), c1.end(),
           c2.cbegin(), c2.cend(),
           ostream_iterator<int>(cout, " "));
    cout << endl;

    // unite the ranges by using set_union()
    cout << "set_union(): ";
    set_union (c1.begin(), c1.end(),
               c2.cbegin(), c2.cend(),
               ostream_iterator<int>(cout, " "));
    cout << endl;

    // intersect the ranges by using set_intersection()
    cout << "set_intersection(): ";
```