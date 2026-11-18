```
iterator erase(const_iterator position);
iterator erase(const_iterator first, const_iterator last);
```

+   4 Effects: An erase operation that erases the last element of a deque invalidates only the past-the-end iterator and all iterators and references to the erased elements. An erase operation that erases the first element of a deque but not the last element invalidates only the erased elements. An erase operation that erases neither the first element nor the last element of a deque invalidates the past-the-end iterator and all iterators and references to all the elements of the deque.

+   5 Complexity: The number of calls to the destructor is the same as the number of elements erased, but the number of calls to the assignment operator is no more than the lesser of the number of elements before the erased elements and the number of elements after the erased elements.

+   6 Throws: Nothing unless an exception is thrown by the copy constructor, move constructor, assignment operator, or move assignment operator of T.

# 23.3.3.5 deque specialized algorithms [deque.special]

```
template <class T, class Allocator>
void swap(deque<T,Allocator>& x, deque<T,Allocator>& y);
```

+   1 Effects: x.swap(y);

# 23.3.4 Class template forward_list [forwardlist]

# 23.3.4.1 Class template forward_list overview [forwardlist.overview]

+   1 A forward_list is a container that supports forward iterators and allows constant time insert and erase operations anywhere within the sequence, with storage management handled automatically. Fast random access to list elements is not supported. [Note: It is intended that forward_list have zero space or time overhead relative to a hand-written C-style singly linked list. Features that would conflict with that goal have been omitted. — end note]

+   2 A forward_list satisfies all of the requirements of a container (Table 96), except that the size() member function is not provided. A forward_list also satisfies all of the requirements for an allocator-aware container (Table 99). In addition, a forward_list provides the assign member functions (Table 100) and several of the optional container requirements (Table 101). Descriptions are provided here only for operations on forward_list that are not described in that table or for operations where there is additional semantic information.

+   3 [Note: Modifying any list requires access to the element preceding the first element of interest, but in a forward_list there is no constant-time way to access a preceding element. For this reason, ranges that are modified, such as those supplied to erase and splice, must be open at the beginning. — end note]

```
namespace std {
template <class T, class Allocator = allocator<T>>
class forward_list {
public:
// types:
typedef value_type& reference;
typedef const value_type const_reference;
typedef implementation-defined iterator; // See 23.2
typedef implementation-defined const_iterator; // See 23.2
```

§ 23.3.4.1