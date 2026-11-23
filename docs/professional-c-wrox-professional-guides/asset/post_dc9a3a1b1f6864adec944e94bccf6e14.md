
Similarly, you can use the *input stream iterator*, `istream_iterator`, to read values from an input stream using the iterator abstraction. Elements are read using `operator>>`. An `istream_iterator` can be used as sources in the algorithms and container methods. Its usage is less common than that of the `ostream_iterator`, so we don't show an example here.

## Insert Iterators

As Chapter 13 mentions, algorithms like `copy()` don't insert elements into a container; they simply replace old elements in a range with new ones. In order to make algorithms like `copy()` more useful, the STL provides three *insert iterator adapters* that actually insert elements into a container. They are templatized on a container type, and take the actual container reference in their constructor. By supplying the necessary iterator interfaces, these adapters can be used as the destination iterators of algorithms like `copy()`. However, instead of replacing elements in the container, they make calls on their container to actually insert new elements.

The basic `insert_iterator` calls `insert(position, element)` on the container, the `back_insert_iterator` calls `push_back(element)`, and the `front_insert_iterator` calls `push_front(element)`.

For example, you can use the `back_insert_iterator` with the `remove_copy_if()` algorithm to populate `vectorTwo` with all elements from `vectorOne` that are not equal to 100:

![](img/54b594caaf7430c479dc1b5dd490a4e6_630_0.png)

```cpp
// The implementation of populate_container() is identical to that shown in
// Chapter 13, so it is omitted here.
vector<int> vectorOne, vectorTwo;
populate_container(vectorOne);

// insert elements into vectorTwo:
back_insert_iterator<vector<int>> inserter(vectorTwo);
remove_copy_if(vectorOne.begin(), vectorOne.end(), inserter,
               [](int i) { return i == 100; });
copy(vectorTwo.begin(), vectorTwo.end(), ostream_iterator<int>(cout, " "));
```

Code snippet from IteratorAdapters\BackInsertIterator.cpp

As you can see, when you use insert iterators, you don't need to size the destination containers ahead of time.

You can also use the `back_inserter()` utility function to create a `back_insert_iterator`. For example, in the previous example, you can remove the line which defines the `inserter` variable and rewrite the `remove_copy_if()` call as follows. The result is exactly the same as the previous implementation:

```cpp
remove_copy_if(vectorOne.begin(), vectorOne.end(),
               back_inserter(vectorTwo), [](int i) { return i == 100; });
```

The `insert_iterator` and `front_insert_iterator` work similarly, except that the `insert_iterator` also takes an initial iterator position in its constructor, which it passes to the first call to `insert(position, element)`. Subsequent iterator position hints are generated based on the return value from each `insert()` call.

One huge benefit of insert_iterator is that it allows you to use associative containers as destinations of the modifying algorithms. Chapter 13 explains that the problem with associative containers is that you are not allowed to modify the elements over which you iterate. By using an insert_iterator, you can insert into elements, allowing the container to sort them properly internally. Associative containers actually support a form of insert() that takes an iterator position, and are supposed to use the position as a “hint,” which they can ignore. When you use an insert_iterator on an associative container, you can pass the begin() or end() iterator of the container to use as the hint. Here is the previous example modified so that the destination container is a set instead of a vector:

```cpp
// The implementation of populateContainer() is identical to that shown in
// Chapter 13, so it is omitted here.
vector<int> vectorOne;
set<int> setOne;
populateContainer(vectorOne);
insert_iterator<set<int> > inserter(setOne, setOne.begin());
remove_copy_if(vectorOne.begin(), vectorOne.end(), inserter,
[](int i){return i%100;});
copy(setOne.begin(), setOne.end(), ostream_iterator<int>(cout, " "));
```

Code snippet from IteratorAdapters/InsertIterator.cpp

Note that the insert_iterator modifies the position hint that it passes to insert() after each call to insert(), such that the position is one past the just-inserted element.

## C++11 Move Iterators

Chapter 9 discusses a new C++11 feature called move semantics, which can be used to prevent unnecessary copying in cases where you know that the source object will be destroyed after an assignment or copy construction. C++11 also introduces a move_iterator. The dereferencing operator for a move_iterator will automatically convert the value to an rvalue reference, which means that the value can be moved to a new destination without the overhead of copying. Before you can use move semantics, you need to make sure your objects are supporting it. The following MoveableClass supports move semantics. For more details, see Chapter 9.

```cpp
class MoveableClass
{
public:
	MoveableClass() {
		cout << "Default constructor" << endl;
	}
	MoveableClass(const MoveableClass& src) {
		cout << "Copy constructor" << endl;
	}
	MoveableClass(MoveableClass&& src) {
		cout << "Move constructor" << endl;
	}
	MoveableClass& operator=(const MoveableClass& rhs) {
		cout << "Copy assignment operator" << endl;
		return *this;
	}
}
```

```cpp
MoveableClass& operator=(MoveableClass&& rhs) {
    cout << "Move assignment operator" << endl;
    return *this;
}
```

Code snippet from IteratorAdapters/MoveIterators.cpp

The constructors and assignment operators are not doing anything useful here, except printing a message to make it easy to see which one is being called. Now that you have this class, you can define a vector and store a few MoveableClass instances in it as follows:

![](img/54b594caaf7430c479dc1b5dd490a4e6_632_0.png)

```cpp
vector<MoveableClass> vecSource;
MoveableClass mc;
vecSource.push_back(mc);
vecSource.push_back(mc);
```

Code snippet from IteratorAdapters/MoveIterators.cpp

The second line of code creates a MoveableClass instance by using the default constructor. The first push_back() call triggers the copy constructor to copy mc into the vector. After this operation, the vector will have space for one element, the first copy of mc.

The second push_back() call triggers the vector to resize itself, to allocate space for the second element. This resizing causes the move constructor to be called to move every element from the old vector to the new resized vector. After that, the copy constructor is triggered to copy mc a second time into the vector. The output should be as follows:

```
Default constructor
Copy constructor
Move constructor
Copy constructor
```

You can create a new vector called vecOne that contains a copy of the elements from vecSource as follows:

```cpp
vector<MoveableClass> vecOne(vecSource.begin(), vecSource.end());
```

Without using move_iterators, this code triggers the copy constructor two times, once for every element in vecSource:

```
Copy constructor
Copy constructor
```

By using the make_move_iterator() function to create move_iterators, the move constructor of MoveableClass is called instead of the copy constructor:

```cpp
vector<MoveableClass> vecTwo(make_move_iterator(vecSource.begin()),
                             make_move_iterator(vecSource.end()));
```

This generates the following output:

```
Move constructor
Move constructor
```

> Once objects have been moved, you should not access the original objects anymore. For example, in the previous example, you should not access objects in vecSource after having moved them to vecTwo. See Chapter 9 for details on move semantics.

## EXTENDING THE STL

The STL includes many useful containers, algorithms, and iterators that you can use in your applications. It is impossible, however, for any library to include all possible utilities that all potential clients might need. Thus, the best libraries are extensible: They allow clients to adapt and add to the basic capabilities to obtain exactly the functionality they require. The STL is inherently extensible because of its fundamental structure of separating data from the algorithms that operate on them. You can write your own container that can work with the STL algorithms by providing an iterator that conforms to the STL standard. Similarly, you can write a function that works with iterators from the standard containers. This section explains the rules for extending the STL and provides sample implementations of extensions.

### Why Extend the STL?

If you sit down to write an algorithm or container in C++, you can either make it adhere to the STL conventions or not. For simple containers and algorithms, it might not be worth the extra effort to follow the STL guidelines. However, for substantial code that you plan to reuse, the effort pays off. First, the code will be easier for other C++ programmers to understand, because you follow well-established interface guidelines. Second, you will be able to use your container or algorithm on the other parts of the STL: algorithms or containers, without needing to provide special hacks or adapters. Finally, it will force you to employ the necessary rigor required to develop solid code.

### Writing an STL Algorithm

Chapter 13 describes a useful set of algorithms which are part of the STL, but you will inevitably encounter situations in your programs for which you need new algorithms. When that happens, it is usually not difficult to write your own algorithm that works with STL iterators just like the standard algorithms.

### find_all()

Suppose that you want to find all the elements matching a predicate in a given range. The find() and find_if() algorithms are the most likely candidate algorithms, but each returns an iterator
