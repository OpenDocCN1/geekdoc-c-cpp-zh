![](bbox=[0.17, 0.02, 0.83, 0.26])

# Figure 9.4. Conversion between Iterator pos and Reverse Iterator rpos

```
#include <algorithm>
using namespace std;
void print (int elem)
{
    cout << elem << ' ';
}

int main()
{
    //create deque with elements from 1 to 9
    deque<int> coll = {1, 2, 3, 4, 5, 6, 7, 8, 9};

    //find position of element with value 2
    deque<int>::const_iterator pos1;
    pos1 = find (coll.cbegin(), coll.cend(), // range
                 2); // value

    //find position of element with value 7
    deque<int>::const_iterator pos2;
    pos2 = find (coll.cbegin(), coll.cend(), // range
                 7); // value

    //print all elements in range [pos1,pos2)
    for_each (pos1, pos2, // range
              print); // operation
    cout << endl;
}
```