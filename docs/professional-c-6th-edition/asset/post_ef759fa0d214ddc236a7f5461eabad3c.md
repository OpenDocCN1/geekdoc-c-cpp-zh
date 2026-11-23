
## Input Stream Iterator: istream_iterator

You can use the input stream iterator, istream_iterator, to read values from an input stream using the iterator abstraction. It is a class template that takes the element type as a template type parameter. Its constructor takes an input stream as a parameter. Elements are read using operator>>. You can use an istream_iterator as a source for algorithms and container member functions.

Suppose you have the following sum() function template that calculates the sum of all the elements in a given common range:

```
template <input_iterator InputIter>
auto sum(InputIter begin, InputIter end)
{
    auto sum { *begin };
    for (auto i = { begin }; i != end; ++i) { sum += *i; }
    return sum;
}
```

Now, an istream_iterator can be used to read integers from the console until the end of the stream is reached. On Windows, this happens when you press Ctrl+Z followed by Enter, while on Linux you press Enter followed by Ctrl+D. The sum() function is used to calculate the sum of all the integers. A default constructed istream_iterator represents the end iterator.

```
println("Enter numbers separated by whitespace.");
println("Press Ctrl+Z followed by Enter to stop.");
istream_iterator<int> numberIter { cin };
istream_iterator<int> enditer;
int result { sum(numberIter, enditer) };
println("Sum: {}", result);
```

## Input Stream Iterator: istreambuf_iterator

One use case of the istreambuf_iterator input stream iterator is to easily read the contents of an entire file with a single statement. A default constructed istreambuf_iterator represents the end iterator. Here is an example:

```
ifstream inputFile { "some_data.txt" };
if (inputFile.fail()) {
    println(cerr, "Unable to open file for reading.");
    return 1;
}
string fileContents {
    istreambuf_iterator<char>{ inputFile },
    istreambuf_iterator<char>{ }
};
println("{}", fileContents);
```

## ITERATOR ADAPTERS

The Standard Library provides a number of iterator adapters, which are special iterators, all defined in <iterator>. They are split into two groups. The first group of adapters are created from a container and are usually used as output iterators:

- back_insert_iterator: Uses push_back() to insert elements into a container
- front_insert_iterator: Uses push_front() to insert elements into a container
- insert_iterator: Uses insert() to insert elements into a container

Other adapters are created from another iterator, not a container, and are usually used as input iterators. Two common adapters are:

- reverse_iterator: Reverse the iteration order of another iterator.
- move_iterator: The dereferencing operator for a move_iterator automatically converts the value to an rvalue reference, so it can be moved to a new destination.

It's also possible to write your own iterator adapters, but this is not covered in this book. Consult one of the Standard Library references listed in Appendix B, “Annotated Bibliography,” for details.

## Insert Iterators

The myCopy() function template as implemented earlier in this chapter does not insert elements into a container; it simply replaces old elements in a range with new ones. To make such algorithms more useful, the Standard Library provides three insert iterator adapters that really insert elements into a container: insert_iterator, back_insert_iterator, and front_insert_iterator. They are all parametrized on a container type and take an actual container reference in their constructor. Because they supply the necessary iterator interfaces, these adapters can be used as the destination iterators for algorithms like myCopy(). However, instead of replacing elements in the container, they make calls on their container to actually insert new elements.

The basic insert_iterator calls insert(position, element) on the container, back_insert_iterator calls push_back(element), and front_insert_iterator calls push_front(element).

The following example uses a back_insert_iterator with myCopy() to populate vectorTwo with copies of all elements from vectorOne. Note that vectorTwo is not first resized to have enough elements, the insert iterator takes care of properly inserting new elements.

```
vector vectorOne { 1, 2, 3, 4, 5, 6, 7, 8, 9, 10 };
vector<int> vectorTwo;

back_insert_iterator<vector<int>> inserter { vectorTwo };
myCopy(cbegin(vectorOne), cend(vectorOne), inserter);

printLn("\n", vectorTwo);
```

As you can see, when you use insert iterators, you don’t need to size the destination containers ahead of time.

You can also use the std::back_inserter() utility function to create a back_insert_iterator. In the previous example, you can remove the line that defines the inserter variable and rewrite the myCopy() call as follows. The result remains the same.

```
myCopy(cbegin(vectorOne), cend(vectorOne), back_inserter(vectorTwo));
```

With class template argument deduction (CTAD), this can also be written as follows:

```
myCopy(cbegin(vectorOne), cend(vectorOne), back_insert_iterator { vectorTwo });
```

The front_insert_iterator and insert_iterator work similarly, except that the insert_iterator also takes an initial position in its constructor, which it passes to the first call to insert(position, element). Subsequent iterator position hints are generated based on the return value from each insert() call.

One benefit of using an insert_iterator is that it allows you to use associative containers as destinations of modifying algorithms. Chapter 20, “Mastering Standard Library Algorithms,” explains that the problem with associative containers is that you are not allowed to modify the keys over which you iterate. By using an insert_iterator, you insert elements instead of modifying existing ones. Associative containers have an insert() member function that takes an iterator position and can use the position as a “hint,” which they can ignore. When you use an insert_iterator on an associative container, you can pass the begin() or end() iterator of the container as the hint. The insert_iterator modifies the iterator hint that it passes to insert() after each call to insert(), such that the position is one past the just-inserted element.

Here is the previous example modified so that the destination container is a set instead of a vector:

```
vector vectorOne { 1, 2, 3, 4, 5, 6, 7, 8, 9, 10 };
set<int> setOne;
insert_iterator<set<int>> inserter { setOne, begin(setOne) };
myCopy(cbegin(vectorOne), cend(vectorOne), inserter);
printLn("\n", setOne);
```

Similar to the back_insert_iterator example, you can use the std::inserter() utility function to create an insert_iterator:

```
myCopy(cbegin(vectorOne), cend(vectorOne), inserter(setOne, begin(setOne)));
```

Or, use class template argument deduction:

```
myCopy(cbegin(vectorOne), cend(vectorOne),
       insert_iterator { setOne, begin(setOne) });
```

## Reverse Iterators

The Standard Library provides an std::reverse_iterator class template that iterates through a bidirectional or random-access iterator in a reverse direction. Every reversible container in the Standard Library, which happens to be every container that’s part of the standard except forward_list and the unordered associative containers, supplies a reverse_iterator type alias and member functions called rbegin() and rend(). These reverse_iterator type aliases are of type std::reverse_iterator<T> with ? equal to the iterator type alias of the container. The member function rbegin() returns a reverse_iterator pointing to the last element of the container, and rend() returns a reverse_iterator pointing to the element before the first element of the container. Applying operator++ to a reverse_iterator calls operator-- on the underlying container iterator, and vice versa. For example, iterating over a collection from the beginning to the end can be done as follows:

```
for (auto iter { begin(collection) }; iter != end(collection); ++iter) {}
```

Iterating over the elements in the collection from the end to the beginning can be done using a reverse_iterator by calling rbegin() and rend(). Note that you still call ++iter.

```
for (auto iter { rbegin(collection) }; iter != rend(collection); ++iter) {}
```

An std::reverse_iterator is useful mostly with algorithms in the Standard Library or your own functions that have no equivalents that work in reverse order. The myFind() function introduced earlier in this chapter searches for the first element in a sequence. If you want to find the last element in the sequence, you can use a reverse_iterator. Note that when you call an algorithm such as myFind() with a reverse_iterator, it returns a reverse_iterator as well. You can always obtain the underlying iterator from a reverse_iterator by calling its base() member function. However, because of how reverse_iterator is implemented, the iterator returned from base() always refers to one element past the element referred to by the reverse_iterator on which it's called. To get to the same element, you must subtract one.

Here is an example of myFind() with a reverse_iterator:

```
vector myVector { 11, 22, 33, 22, 11 };
auto it1 { myFind(begin(myVector), end(myVector), 22) };
auto it2 { myFind(rbegin(myVector), rend(myVector), 22) };
if (it1 == end(myVector) && it2 == rend(myVector)) {
    println("Found at position {} going forward.",
            distance(begin(myVector), it1));
    println("Found at position {} going backward.",
            distance(begin(myVector), --it2.base()));
} else {
    println("Failed to find.");
}
```

The output of this program is as follows:

```
Found at position 1 going forward.
Found at position 3 going backward.
```

## Move Iterators

Chapter 9, “Mastering Classes and Objects,” discusses move semantics, which can be used to prevent unnecessary copying in cases where you know that the source object will be destroyed after an assignment operation or copy construction, or explicitly when using std::move(). The Standard Library provides an iterator adapter called std::move_iterator. The dereferencing operator of a move_iterator automatically converts the value to an rvalue reference, which means that the value can be moved to a new destination without the overhead of copying. Before you can use move semantics, you need to make sure your objects are supporting it. The following MoveableClass supports move semantics. For more details, see Chapter 9.

```
class MoveableClass
{
    public:
```
