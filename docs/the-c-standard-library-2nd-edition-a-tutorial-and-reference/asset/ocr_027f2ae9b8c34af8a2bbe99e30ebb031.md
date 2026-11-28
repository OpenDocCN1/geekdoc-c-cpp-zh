# # 7.7 Sets and Multisets

Set and multiset containers sort their elements automatically according to a certain sorting criterion.

The difference between the two types of containers is that multisets allow duplicates, whereas sets do not (see Figure 7.12 and the earlier discussion on this topic in Chapter 6).

![](bbox=[0.25, 0.23, 0.77, 0.44])

To use a set or a multiset, you must include the header file set>:

```
```c++
#include <set>
```
```

There, the types are defined as class templates inside namespace std:

```
```cpp
namespace std {
 template <typename T,
 typename Compare = less<T>,
 typename Allocator = allocator<T> >
 class set;
 
 template <typename T,
 typename Compare = less<T>,
 typename Allocator = allocator<T> >
 class multiset;
}
```
```

The elements of a set or a multiset may have any type T that is comparable according to the sorting criterion. The optional second template argument defines the sorting criterion. If a special sorting criterion is not passed, the default criterion less is used. The function object less sorts the elements by comparing them with operator < (see Section 10.2.1, page 487, for details about less). The optional third template parameter defines the memory model (see Chapter 19). The default memory model is the model allocator, which is provided by the C++ standard library.

The sorting criterion must define strict weak ordering, which is defined by the following four properties: