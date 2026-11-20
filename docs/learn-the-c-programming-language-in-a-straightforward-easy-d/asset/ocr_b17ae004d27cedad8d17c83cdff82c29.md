# 40.4.7 sw::span

Some containers and types store their elements in a sequence, one next to the other. This is the case for arrays and vectors. We can represent such containers with a pointer to their first element plus the length of the container. A std::span class template from a <span> header is just that. A reference to a span of contiguous container elements. One reason to use the std::span, is that it is cheap to construct and copy. Span does not own a vector or an array it references. However, it can change the value of the elements. To create a span from a vector we use:

```
#include <iostream>
#include <vector>
#include <span>

int main()
{
    std::vector<int> v = { 1, 2, 3 };
    std::span<int> myintspan = v;
    myintspan[2] = 256;

    for (auto el : v)
    {
        std::cout << el << '\n';
    }
}
```

Here, we created a span that references vector elements. Then we used the span to change the vector's third element. With span, we do not have to worry about passing a pointer and a length around, and we just use the neast syntax of a span wrapper. Since the size of the vector can change, we say our span has a dynamic extent. We can create a fixed-size span from a fixed-sized array. We say our span now has a static extent.

Example:

```
#include <iostream>
#include <span>

int main()
{

```