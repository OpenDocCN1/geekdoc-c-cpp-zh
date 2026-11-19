| vector<elementType> | |
| :--- | :--- |
| `+vector<elementType>()` | Constructs an empty vector with the specified element type. |
| `+vector<elementType>(size: int)` | Constructs a vector with the initial size, filled with default values. |
| `+vector<elementType>(size: int, defaultValue: elementType)` | Constructs a vector with the initial size, filled with specified values. |
| `+push_back(element: elementType): void` | Appends the element in this vector. |
| `+pop_back(): void` | Removes the last element from this vector. |
| `+size(): unsigned const` | Returns the number of the elements in this vector. |
| `+at(index: int): elementType const` | Returns the element at the specified index in this vector. |
| `+empty(): bool const` | Returns true if this vector is empty. |
| `+clear(): void` | Removes all elements from this vector. |
| `+swap(v2: vector): void` | Swaps the contents of this vector with the specified vector. |

FIGURE 12.2 The vector class functions as a resizable array.

You can also create a vector with the initial size, filled with default values. For example, the following code creates a vector of initial size 10 with default values 0.

```
vector<int> intVector(10);
```

A vector can be accessed using the array subscript operator []. For example,

```
cout << intVector[0];
```

displays the first element in the vector.

Caution To use the array subscript operator [], the element must already exist in the vector. Like array, the index is 0-based in a vector—i.e., the index of the first element in the vector is 0 and the last one is v.size() - 1. To use an index beyond this range would cause errors.

Listing 12.8 gives an example of using vectors.

# LISTING 12.8 TestVector.cpp

```
1 #include <iostream>
2 #include <vector>
3 #include <string>
4 using namespace std;
5
6 int main()
7 {
8 vector<int> intVector;
9
10 // Store numbers 1, 2, 3, 4, 5, ..., 10 to the vector
11 for (int i = 0; i < 10; i++)
12 intVector.push_back(i + 1);
13
14 // Display the numbers in the vector
15 cout << "Numbers in the vector: ";
16 for (int i = 0; i < intVector.size(); i++)
17 cout << intVector[i] << " ";
```

vector index range

vector header

string header

create a vector

append int value

vector size

vector subscript