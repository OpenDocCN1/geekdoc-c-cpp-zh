```
std::cout << "Not found.";
}
}
```

# CHAPTER 38 C++ STANDARD LIBRARY AND FRIENDS

Iterator now points at a map element. Map elements are pairs that consist of the first element - the key and the second element – the value. To access these using an iterator, first we must dereference an iterator using the arrow operator ->. Then we call the pair's first member variable for a key and second for a value.

# 38.1.5 std::pair

The std::pair class template is a wrapper that can represent a pair of values. To use the std::pair, we need to include the <utility> header. To access the first value in a pair, we use the first member variable. To access the second value in a pair, we use the .second member variable. Example:

```
#include <iostream>
#include <utility>
int main()
{
std::pair<int, double> mypair = { 123, 3.14 };
std::cout << "The first element is: " << mypair.first << '\n';
std::cout << "The second element is: " << mypair.second << '\n';
}
```

Another way to create a pair is through a std::make_pair function:

```
#include <iostream>
#include <utility>
int main()
{
int x = 123;
double d = 3.14;
std::pair<int, double> mypair = std::make_pair(x, d);
std::cout << "The first element is: " << mypair.first << '\n';
```