```
#include <functional>

int main()
{
    std::vector<int> v = { 1, 5, 2, 15, 3, 10 };
    std::sort(v.begin(), v.end(), std::greater<int>());
}
```

# CHAPTER 38 C++ STANDARD LIBRARY AND FRIENDS

```
for (auto el : v)
{
    std::cout << el << '\n';
}
}
```

Comparator or a comparison function is a so-called function object defined inside the <functional> header. We can define our custom function object via the so-called unnamed functions called lambda functions or lambdas. More on this later in the book. The third parameter of the std::sort function is often called a predicate. A predicate is a function or a function object returning true or false. Standard-library functions such as std::sort accept predicates as one of their arguments. Yes, it is a lot of text and theory, but do not worry about it at the moment. Just remember there are built-in functions in the standard library, and learning how to use them is the catch. It will all become clear through examples.

# 38.4.2 std::find

To find a certain element by value and return an iterator pointing at that element, we use the std::find function. To search for a value of 5 in our vector, we use:

```
#include <iostream>
#include <vector>
#include <algorithm>

int main()
{
    std::vector<int> v = { 1, 5, 2, 15, 3, 10 };
    auto result = std::find(v.begin(), v.end(), 5);

    if (result!=v.end())
    .
```