
| Operation | Effect |
| :--- | :--- |
| `c.push_front(elem)` | Inserts a copy of `elem` at the beginning |
| `c.pop_front()` | Removes the first element (does not return it) |
| `c.insert_after(pos, elem)` | Inserts a copy of `elem` after iterator position `pos` and returns the position of the new element |
| `c.insert_after(pos, n, elem)` | Inserts `n` copies of `elem` after iterator position `pos` and returns the position of the first new element (or `pos` if there is no new element) |
| `c.insert_after(pos, beg, end)` | Inserts a copy of all elements of the range `[beg,end)` after iterator position `pos` and returns the position of the last new element (or `pos` if there is no new element) |
| `c.insert_after(pos, initlist)` | Inserts a copy of all elements of the initializer list `initlist` after iterator position `pos` and returns the position of the first new element (or `pos` if there is no new element) |
| `c.emplace_after(pos, args...)` | Inserts a copy of an element initialized with `args` after iterator position `pos` and returns the position of the new element (since C++11) |
| `c.emplace_front(args ...)` | Inserts a copy of an element initialized with `args` at the beginning (returns nothing; since C++11) |
| `c.erase_after(pos)` | Removes the element after iterator position `pos` (returns nothing) |
| `c.erase_after(beg, end)` | Removes all elements of the range `[beg,end)` (returns nothing) |
| `c.remove(val)` | Removes all elements with value `val` |
| `c.remove_if(op)` | Removes all elements for which `op(elem)` yields true |
| `c.resize(num)` | Changes the number of elements to `num` (if `size()` grows new elements are created by their default constructor) |
| `c.resize(num, elem)` | Changes the number of elements to `num` (if `size()` grows new elements are copies of `elem`) |
| `c.clear()` | Removes all elements (empties the container) |

Table 7.32. Insert and Remove Operations of Forward Lists

![](img/12dcf0d57e9ed461434b4913ccb9487f_319_0.png)

Figure 7.9. Inserting Elements at the Beginning of a Forward List

## Find and Remove or Insert

The drawbacks of having a singly linked list, where you can only traverse forward, get even worse when trying to find an element to insert or delete something there. The problem is that when you find the element, you are too far, because to insert or delete something there you have to manipulate the element before the element you are searching for. For this reason, you have to find an element by determining whether the next element fits a specific criterion. For example:

```cpp
// cont/forwardlistfind1.cpp
#include <forward_list>
#include "print.hpp"
using namespace std;

int main()
{
    forward_list<int> list = { 1, 2, 3, 4, 5, 97, 98, 99 };

    // find the position before the first even element
    auto posBefore = list.before_begin();
    for (auto pos=list.begin(); pos!=list.end(); ++pos, ++posBefore) {
        if (*pos % 2 == 0) {
            break; // element found
        }
    }

    // and insert a new element in front of the first even element
    list.insert_after(posBefore, 42);
    PRINT_ELEMENTS(list);
}
```

Here, pos iterates over the list to find a specific element, whereas posBefore is always before pos to be able to return the position of the element before the element searched for (see Figure 7.10). So, the program has the following output:
1 42 2 3 4 5 97 98 99

Alternatively, you can use the next() convenience function for iterators, which is available since C++11 (see Section 9.3.2, page 443):

```cpp
#include <iterator>
...
auto posBefore = list.before_begin();
for ( ; next(posBefore)!=list.end(); ++posBefore ) {
    if (*next(posBefore) % 2 == 0) {
        break; // element found
    }
}
```

![](img/12dcf0d57e9ed461434b4913ccb9487f_321_0.png)

Figure 7.10. Searching for a Position to Insert or Delete

If this is something you need more often, you might define your own algorithms to find a position before the element that has a specific value or fulfills a specific condition:

```cpp
// cont/findbefore.hpp

template <typename InputIterator, typename Tp>
inline InputIterator
find_before (InputIterator first, InputIterator last, const Tp& val)
{
  if (first==last) {
    return first;
  }

  InputIterator next(first);
  ++next;
  while (next!=last && !(*next==val)) {
    ++next;
    ++first;
  }

  return first;
}
```

```cpp
template <typename InputIterator, typename Pred>
inline InputIterator
find_before_if (InputIterator first, InputIterator last, Pred pred)
{
  if (first==last) {
    return first;
  }

  InputIterator next(first);
  ++next;
  while (next!=last && !pred(*next)) {
    ++next;
    ++first;
  }

  return first;
}
```

With these algorithms, you can use lambdas to find the corresponding position (for the complete example, see cont/findfirst2.cpp):

```cpp
// find the position before the first even element
auto posBefore = find_before_if (list.begin(), list.end(),
                                 [] (int i) {
                                     return i%2==0;
                                 });

// and insert a new element in front of it
list.insert_after(posBefore, 42);
```

You have to call find_before_if() with the position returned by before_begin(). Otherwise, you skip the first element. To avoid undefined behavior if you pass begin(), the algorithms first check whether the beginning of the range is equal to the end. A better approach would have been to let forward lists provide corresponding member functions, but this is, unfortunately, not the case.

## Splice Functions and Functions to Change the Order of Elements

As with lists, forward lists have the advantage that you can remove and insert elements at any position in constant time. If you move elements from one container to another, this advantage doubles in that you need to redirect only some internal pointers. For this reason, forward lists provide almost the same member functions to splice lists or to change the order of elements. You can call these operations to move elements inside a single list or between two lists, provided that the lists have the same type. The only difference from lists is that splice_after() is provided instead of splice(), because the position of the element in front of the element where the splice applies is passed.

Table 7.33 lists these functions. They are covered in detail in Section 8.8, page 420. The following program demonstrates how to use the splice functions for forward lists. Here the first element with value 3 in the forward list ll is moved before the first element with value 99 in l2:

```cpp
// cont/forwardlistsplice1.cpp
#include <forward_list>
#include "print.hpp"
using namespace std;
int main()
{
    forward_list<int> ll = { 1, 2, 3, 4, 5 };
    forward_list<int> l2 = { 97, 98, 99 };
    // find 3 in ll
    auto pos1=ll.before_begin();
    for (auto pb1=ll.begin(); pb1 != ll.end(); ++pb1, ++pos1) {
        if (*pb1 == 3) {
            break; // found
        }
    }

    // find 99 in l2
    auto pos2=l2.before_begin();
    for (auto pb2=l2.begin(); pb2 != l2.end(); ++pb2, ++pos2) {
        if (*pb2 == 99) {
            break; //found
        }
    }

    // splice 3 from ll to l2 before 99
    ll.splice_after(pos2, l2, // destination
                    pos1); // source

    PRINT_ELEMENTS(ll, "ll: ");
    PRINT_ELEMENTS(l2, "l2: ");
}
```

| Operation | Effect |
| :--- | :--- |
| c.unique() | Removes duplicates of consecutive elements with the same value |
| c.unique(op) | Removes duplicates of consecutive elements, for which op() yields true |
| c.splice_after(pos, c2) | Moves all elements of c2 to c right behind the iterator position pos |
| c.splice_after(pos, c2, c2pos) | Moves the element behind c2pos in c2 right after pos of forward list c (c and c2 may be identical) |
| c.splice_after(pos, c2, c2beg, c2end) | Moves all elements between c2beg and c2end (both not included) in c2 right after pos of forward list c (c and c2 may be identical) |
| c.sort() | Sorts all elements with operator < |
| c.sort(op) | Sorts all elements with op() |
| c.merge(c2) | Assuming that both containers contain the elements sorted, moves all elements of c2 into c so that all elements are merged and still sorted |
| c.merge(c2, op) | Assuming that both containers contain the elements sorted by the sorting criterion op(), moves all elements of c2 into c so that all elements are merged and still sorted according to op() |
| c.reverse() | Reverses the order of all elements |

Table 7.33. Special Modifying Operations for Forward Lists
