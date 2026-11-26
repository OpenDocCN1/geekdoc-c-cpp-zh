# Partitioning a Range

std::partition() helps partition an input range into two sections—one that satisfies a unary predicate and another that doesn't:

```
bool IsEven(const int& num) // unary predicate
{
    return ((num % 2) == 0);
}
...
partition(numsInVec.begin(), numsInVec.end(), IsEven);
```

std::partition(), however, does not guarantee the relative order of elements within each partition. To maintain relative order, when that is important, you should use std::stable_partition():

```
stable_partition(numsInVec.begin(), numsInVec.end(), IsEven);
```

Listing 23.11 demonstrates the use of these algorithms.

# Input

# Listing 23.11 Using partition() and stable_partition() to Partition a Range of Integers into Even and Odd Values

```
0: #include <algorithm>
1: #include <vector>
2: #include <iostream>
3: using namespace std;
4:
5: auto IsEven = [](const int& num) { return((num % 2) == 0); };
6:
7: template <typename T>
8: void DisplayContents(const T& container)
9: {
10:    for_each(container.begin(), container.end(),
11:             [](auto& element) { cout << element << ' '; });
12:
13:   cout << "\n| Number of elements: " << container.size() << endl;
14: }
15:
16: int main()
17: {
18:    vector<int> numsInVec{ 2017, 0, -1, 42, 10101, 25 };
```