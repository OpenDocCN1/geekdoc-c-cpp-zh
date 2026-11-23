# # Input Stream Iterator

You can use the input stream iterator, istream_iterator, to read values from an input stream using the iterator abstraction. It is a class template that takes the element type as a type parameter. Elements are read using operator>>. You can use an istream_iterator as a source for algorithms and container methods.

For example, the following piece of code reads integers from the console until the end of the stream is reached. On Windows, this happens when you press Ctrl+Z followed by Enter, while on Linux you press Enter followed by Ctrl+D. The accumulate() algorithm is used to sum all the integers together. Note that the default constructor of istream_iterator creates an end iterator.

```
```cpp
cout << "Enter numbers separated by white space." << endl;
cout << "Press Ctrl+Z followed by Enter to stop." << endl;
istream_iterator<int> numbersIter(cin);
istream_iterator<int> endIter;
int sum = accumulate(numbersIter, endIter, 0);
cout << "Sum: " << sum << endl;
```
```

Take a moment to reflect on this code. If you remove all the output statements and the variable declarations, the only line left is the call to accumulate(). Thanks to algorithms and input stream iterators, this single line of code reads any number of integers from the console and sums them together, without using any explicit loops.

# # ITERATOR ADAPTORS

The Standard Library provides three iterator adaptors, which are special iterators built on top of other iterators. All three are defined in the <iterator> header. It's also possible to write your own iterator adaptors, but this is not covered in this book. Consult one of the books on the Standard Library listed in Appendix B for details.

# # Reverse Iterators

The Standard Library provides an std::reverse_iterator class template that iterates through a bidirectional or random access iterator in a reverse direction. Every reversible container in the Standard Library, which happens to be every container that's part of the standard except forward_list and the unordered associative containers, supplies a reverse_iterator type alias and methods called rbegin() and rend(). These reverse_iterator type aliases are of type std::reverse_iterator<> with ? equal to the iterator type alias of the container. The method rbegin() returns a reverse_iterator pointing to the last element of the container, and rend() returns a reverse_iterator pointing to the element before the first element of the container. Applying operator++ to a reverse_iterator calls operator-- on the underlying iterator, and vice versa. For example, iterating over a collection from the beginning to the end can be done as follows:

```
```cpp
for (auto iter = begin(collection); iter != end(collection); ++iter) {}
```
```

Iterating over the elements in the collection from the end to the beginning can be done using a reverse_iterator by calling rbegin() and rend(). Note that you still call ++iter:

```
```cpp
for (auto iter = rbegin(collection); iter != rend(collection); ++iter) {}
```
```