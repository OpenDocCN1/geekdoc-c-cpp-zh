```
for (auto el : myset)
{
```

```
std::cout << el << '\n';
}
}
```

To insert an element into a set, we use the set's .insert(value) member function.
To insert two new elements, we use:

```
#include <iostream>
#include <set>

int main()
{
    std::set<int> myset = { 1, 2, 3, 4, 5 };
    myset.insert(10);
    myset.insert(42);
    for (auto el : myset)
    {
        std::cout << el << '\n';
    }
}
```

Since the set holds unique values, the attempt to insert duplicate values will not succeed.

# 38.1.4 std::map

The map is an associative container that holds key-value pairs. Keys are sorted and unique. A map is also implemented as a balanced binary tree/graph. So now, instead of one value per element, we have two. To use a map, we need to include the header. To define a map, we use the std::map<type1, type2> map_name syntax. Here the type1 represents the type of the key, and type2 represents the type of a value. To initialize a map of int char pairs, for example, we can write:

```
#include <map>
```