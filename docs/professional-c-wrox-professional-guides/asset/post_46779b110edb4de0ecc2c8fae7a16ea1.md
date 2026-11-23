
## C++11 array

The C++11 std::array class, defined in the <array> header file, is similar to the vector except that it is of a fixed size; it cannot grow or shrink in size. The purpose of this is to allow an array to be allocated on the stack, rather than always demanding heap access as vector does. Just like vectors, arrays support random access iterators, and elements are stored in contiguous memory. It has support for front(), back(), at() and operator[]. It also supports a fill() method to fill the array with a specific element. Because it is fixed in size, it does not support push_back(), pop_back(), insert(), erase(), clear(), resize(), reserve() and capacity(). The following small example demonstrates how to use the array class. Note that the array declaration requires two template parameters; the first specifies the type of the elements, and the second specifies the fixed number of elements in the array.

![](img/54b594caaf7430c479dc1b5dd490a4e6_449_0.png)

```
// Create an array of 3 integers and initialize them
// with the given initializer_list using uniform initialization.
array<int, 3> arr = {9, 8, 7};

// Output the size of the array.
cout << "Array size = " << arr.size() << endl;

// Output the contents of the array using iterators.
for (auto iter = arr.cbegin(); iter != arr.cend(); ++iter)
    cout << " *iter = " << *iter << endl;

cout << " * Performing arr.fill(3)..." << endl;
// Use the fill method to change the contents of the array.
arr.fill(3);

// Output the contents using the range-based for loop.
for (auto i : arr)
    cout << " i = " << i << endl;
```

Code snippet from std_array_std_array.cpp

The output of the preceding code is as follows:

```
Array size = 3
9
8
7
Performing arr.fill(3)...
3
3
3
```

## C++11 forward_list

The forward_list introduced by C++11, defined in the <forward_list> header file, is similar to the list except that the forward_list is a singly linked list while the list is a doubly linked list. This means that the forward_list supports only forward iteration and because of this, ranges need to be specified differently compared to a list. If you want to modify any list, you need access to the element before the first element of interest. Since a forward_list does not have an iterator that supports going backward, there is no easy way to get to the preceding element. For this reason, ranges that will be modified, for example ranges supplied to erase and splice, must be open at the beginning. The begin() function seen earlier returns an iterator to the first element and thus can be used only to construct a range that is closed at the beginning. The forward_list class defines a before_begin() method, which returns an iterator that points to an imaginary element before the beginning of the list. You cannot dereference this iterator as it points to invalid data. However, incrementing this iterator by one will make it the same as the iterator returned by begin(); therefore, it can be used to make a range that is open at the beginning. The following table sums up the differences between a list and a forward_list.

| OPERATION | list | forward_list |
| :--- | :--- | :--- |
| back() | x | |
| before_begin() | | x |
| begin() | x | x |
| cbefore_begin() | | x |
| cbegin() | x | x |
| cend() | x | x |
| clear() | x | x |
| crbegin() | x | |
| crend() | x | |
| emplace() | x | |
| emplace_after() | | x |
| emplace_back() | x | |
| emplace_front() | x | x |
| empty() | x | x |
| end() | x | x |
| erase() | x | |
| erase_after() | | x |
| front() | x | x |
| insert() | x | |
| insert_after() | | x |
| iterator / const_iterator | x | x |
| merge() | x | x |
| pop_back() | x | |
| pop_front() | x | x |
| push_back() | x | |
| push_front() | x | x |
| rbegin() | x | |
| remove() | x | x |
| remove_if() | x | x |
| rend() | x | |
| resize() | x | x |
| reverse() | x | x |
| reverse_iterator / const_reverse_iterator | x | |
| size() | x | |
| sort() | x | x |
| splice() | x | |
| splice_after() | | x |
| swap() | x | x |
| unique() | x | x |

Constructors and assignment operators are similar between a `list` and a `forward_list`. The standard says that `forward_list`s should try to use minimal space. That's the reason why there is no `size()` method, because by not providing it, there is no need to store the size of the list. The following example demonstrates the use of `forward_list`s:

```
// Create 3 forward lists and use an initializer_list
// to initialize their elements (uniform initialization).
forward_list<int> lst1 = {5, 6};
forward_list<int> lst2 = {7, 8, 3, 4};
forward_list<int> lst3 = {7, 8, 9};
// Insert lst2 at the front of lst1 using splice.
lst1.splice_after(lst1.before_begin(), lst2);
// Add number 0 at the beginning of the lst1.
lst1.push_front(0);
// Insert lst3 at the end of lst1.
// For this, we first need an iterator to the last element.
auto iter = lst1.before_begin();
auto iterTemp = iter;
while (++iterTemp != lst1.end())
    ++iter;
lst1.insert_after(iter, lst3.begin(), lst3.end());
// Output the contents of lst1.
for (auto& i : lst1)
    cout << i << ' ';
```

To insert lst3, we need an iterator to the last element in the list. However, since this is a forward_list, we cannot use --(lst1.end()), so we need to iterate over the list from the beginning and stop at the last element. The output of this example is as follows:

0 1 2 3 4 5 6 7 8 9

## CONTAINER ADAPTERS

In addition to the standard sequential containers, the STL provides three container adapters: queue, priority_queue, and stack. Each of these adapters is a wrapper around one of the sequential containers. The intent is to simplify the interface and to provide only those features that are appropriate for the stack or queue abstraction. For example, the adapters don't provide iterators or the capability to insert or erase multiple elements simultaneously.

> The container adapters' interfaces may be too limiting for your needs. If so, you can use the sequential containers directly or write your own, more full-featured, adapters. See Chapter 29 for details on the adapter design pattern.

### queue

The queue container adapter, defined in the header file <queue>, provides standard “first-in, first-out” (FIFO) semantics. As usual, it’s written as a class template, which looks like this:

```
template <class T, class Container = deque<T> > class queue;
```

The T template parameter specifies the type that you intend to store in the queue. The second template parameter allows you to stipulate the underlying container that the queue adapts. However, the queue requires the sequential container to support both push_back() and pop_front(), so you only have two built-in choices: deque and list. For most purposes, you can just stick with the default deque.

### queue Operations

The queue interface is extremely simple: There are only eight methods plus the constructor and the normal comparison operators. The push() and emplace() methods add a new element to the tail of the queue, and pop() removes the element at the head of the queue. You can retrieve references to, without removing, the first and last elements with front() and back(), respectively. As usual, when called on const objects, front() and back() return const references; and when called on non-const objects they return non-const (read/write) references.

> pop() does not return the element popped. If you want to retain a copy, you must first retrieve it with front().

The queue also supports size(), empty() and swap(). See the Standard Library Reference resource on the website for details.

### queue Example: A Network Packet Buffer

When two computers communicate over a network, they send information to each other divided up into discrete chunks called packets. The networking layer of the computer's operating system must pick up the packets and store them as they arrive. However, the computer might not have enough bandwidth to process all of them at once. Thus, the networking layer usually buffers, or stores, the packets until the higher layers have a chance to attend to them. The packets should be processed in the order they arrive, so this problem is perfect for a queue structure. The following is a small PacketBuffer class, with comments explaining the code, that stores incoming packets in a queue until they are processed. It's a template so that different layers of the networking layer can use it for different kinds of packets, such as IP packets or TCP packets. It allows the client to specify a maximum size because operating systems usually limit the number of packets that can be stored, so as not to use up too much memory. When the buffer is full, subsequently arriving packets are ignored.

```
template <typename T>
class PacketBuffer
{
public:
    // If maxSize is 0, the size is unlimited, because creating
    // a buffer of size 0 makes little sense. Otherwise only
    // maxSize packets are allowed in the buffer at any one time.
    PacketBuffer(size_t maxSize = 0);
    // Stores a packet in the buffer.
    // Returns false if the packet has been discarded because
    // there is no more space in the buffer, true otherwise.
    bool bufferPacket(const T& packet);
    // Returns the next packet. Throws out_of_range
    // if the buffer is empty.
    T getNextPacket() throw(std::out_of_range);
protected:
    std::deque<T> myPackets;
    int mMaxSize;
};
template <typename T>
```
