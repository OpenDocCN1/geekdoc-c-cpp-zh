```
```cpp
// Insert sample integers into the vector:
integers.push_back(50);
integers.push_back(1);
```
```

Listing 17.2 demonstrates the use of `push_back()` to dynamically add elements to `std::vector`.

# Input

# Listing 17.2 Inserting Elements in a Vector by Using `push_back()`

```
```cpp
0: #include <iostream>
1: #include <vector>
2: using namespace std;
3:
4: int main()
5: {
6:     vector<int> integers;
7:
8:     // Insert sample integers into the vector:
9:     integers.push_back(50);
10:    integers.push_back(1);
11:    integers.push_back(987);
12:    integers.push_back(1001);
13:
14:    cout << "The vector contains ";
15:    cout << integers.size() << " Elements" << endl;
16:
17:    return 0;
18: }
```
```

# Output

The vector contains 4 Elements

# Analysis

`push_back()`, as shown in Lines 9 through 12, is a `vector` class's public member function that inserts objects at the end of a dynamic array. Note the use of the function `size()`, which returns the number of elements held in the vector.

# List Initialization

C++ features the class `std::initializer_list<>`, which, when supported, enables you to instantiate and initialize elements in a container as you would in a static array. `std::vector`, like most other containers, supports list initialization by allowing you to instantiate a vector with elements in one line (rather than many lines, as in Listing 17.2):