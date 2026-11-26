```
```cpp
int main()
{
    vector<int> numsInVec;

    for(int count = 0; count < 10; ++count)
        numsInVec.push_back(count);

    cout << "Displaying the vector of integers: " << endl;

    // Display the array of integers
    for_each(numsInVec.begin(), // Start of range
             numsInVec.end(), // End of range
             Double<>()); // Unary Function object

    return 0;
}
```
```

2. Add a member integer that is incremented every time `operator()` is used. Note that such a functor cannot be a `const` function.

```
```cpp
#include<vector>
#include<iostream>
#include<algorithm>
using namespace std;

template <typename elementType = int>
struct Double
{
    int count = 0;
    void operator() (const elementType element)
    {
        ++count;
        cout << element * 2 << ' ';
    }
};

int main()
{
    vector<int> numsInVec;

    for(int count = 0; count < 10; ++count)
        numsInVec.push_back(count);

    cout << "Displaying the vector of integers: " << endl;

    Double<int> doubleElement;
```
```