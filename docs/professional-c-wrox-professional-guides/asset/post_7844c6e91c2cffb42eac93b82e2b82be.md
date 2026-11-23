
```cpp
for (auto iter = doubleVector.begin();
     iter != doubleVector.end(); ++iter) {
   *iter /= max;
   cout << *iter << " ";
}
```

Code snippet from TestScores/TestScoresIterator.cpp

In this example, the compiler will automatically derive the type of the variable iter based on the right-hand side of the initializer, which in this case is the result of the call to begin().

Using the range-based for loop of C++11, the loop can be simplified even further. The range-based for loop is introduced in Chapter 1. The following code does exactly the same as the previous implementations of the loop:

```cpp
for (auto d : doubleVector) {
  d /= max;
  cout << d << " ";
}
```

Code snippet from TestScores/TestScoresIterator.cpp

This looks much more elegant than the other versions of the loop.

## Accessing Fields of Object Elements

If the elements of your container are objects, you can use the -> operator on iterators to call methods or access members of those objects. For example, the following small program creates a vector of 10 strings, then iterates over all of them appending a new string to the old one:

```cpp
vector<string> stringVector(10, "hello");
for (auto it = stringVector.begin(); it != stringVector.end(); ++it) {
  it->append(" there");
}
```

Code snippet from VectorIterators/AccessingFields.cpp

Or, using the range-based for loop, it can be written as follows:

```cpp
vector<string> stringVector(10, "hello");
for (auto& stx : stringVector) {
  stx.append(" there");
}
```

Code snippet from VectorIterators/AccessingFields.cpp

## const_iterator

The normal iterator is read/write. However, if you call begin() and end() on a const object, you receive a const_iterator. The const_iterator is read-only; you cannot modify the elements. An iterator can always be converted to a const_iterator, so it's always safe to write something like this:

```
vector<type>::const_iterator it = myVector.begin();
```

However, a const_iterator cannot be converted to an iterator. If myVector is const, the following line doesn't compile:

```
vector<type>::iterator it = myVector.begin();
```

> If you do not need to modify the elements of a vector, you should use a const_iterator. This rule will make it easier to guarantee correctness of your code and allows compilers to perform certain optimizations.

When using the auto keyword of C++11, using const_iterators looks a bit different. Suppose you write the following code:

```
vector<string> stringVector(10, "hello");
for (auto iter = stringVector.begin();
     iter != stringVector.end(); ++iter) {
        cout << *iter << endl;
    }
```

Because of the auto keyword, the compiler will decide the type of the iter variable automatically and will make it a normal iterator, meaning that you can read and write to the iterator. If you want a read-only const_iterator in combination with using auto, then you need to use cbegin() and cend() instead of the normal begin() and end() as follows:

![](img/54b594caaf7430c479dc1b5dd490a4e6_433_0.png)

```
vector<string> stringVector(10, "hello");
for (auto iter = stringVector.cbegin();
     iter != stringVector.cend(); ++iter) {
        cout << *iter << endl;
    }
```

Code snippet from VectorIterators/ConstIterator.cpp

Now the compiler will use the const_iterator as type for the variable iter because that's what cbegin() returns.

## Iterator Safety

Generally, iterators are about as safe as pointers: extremely insecure. For example, you can write code like this:

```
vector<int> intVector;
auto it = intVector.end();
*it = 10; // BUG: it doesn't refer to a valid element.
```

Recall that the iterator returned by end() is past the end of the vector. Trying to dereference it results in undefined behavior. However, the iterators themselves are not required to perform any verification.

> Remember that end() returns an iterator past the end of the container, not the iterator referring to the last element of the container.

Another problem can occur if you use mismatched iterators. For example, the following code initializes an iterator from vectorTwo and tries to compare it to the end iterator for vectorOne. Needless to say, this loop will not do what you intended, and may never terminate. Dereferencing the iterator in the loop will likely produce undefined results.

```
vector<int> vectorOne(10);
vector<int> vectorTwo(10);
// Fill in the vectors.
// BUG: Infinite loop.
for (auto it = vectorTwo.begin(); it != vectorOne.end(); ++it) {
// Loop body
}
```

> Some C++ runtimes, for example Microsoft Visual C++, will give an assertion error at run time for both of the preceding problems when running a debug build of your program.

## Other Iterator Operations

The vector iterator is random access, which means that you can move it backward or forward, or jump around. For example, the following code eventually changes the fifth element (index 4) in the vector to the value 4:

```
vector<int> intVector(10, 0);
auto it = intVector.begin();
it += 5;
--it;
*it = 4;
```

## Iterators versus Indexing

Given that you can write a for loop that uses a simple index variable and the size() method to iterate over the elements of the vector, why should you bother using iterators? That's a valid question, for which there are three main answers:

- Iterators allow you to insert and delete elements and sequences of elements at any point in the container. See the following “Adding and Removing Elements” section.
- Iterators allow you to use the STL algorithms, which are discussed in Chapter 13.
- Using an iterator to access each element sequentially is often more efficient than indexing the container to retrieve each element individually. This generalization is not true for vectors, but applies to lists, maps, and sets.

## Adding and Removing Elements

As you have already read, you can append an element to a vector with the push_back() method. The vector provides a parallel remove method called pop_back().

> pop_back() does not return the element that it removed. If you want the element you must first retrieve it with back().

You can also insert elements at any point in the vector with the insert() method, which adds one or more elements to a position specified by an iterator, shifting all subsequent elements down to make room for the new ones. There are three different overloaded forms of insert(): one that inserts a single element, one that inserts n copies of a single element, and one that inserts elements from an iterator range. Recall that the iterator range is half-open, such that it includes the element referred to by the starting iterator but not the one referred to by the ending iterator. C++11 adds two more insert() overloads: one that inserts a single element by moving the given element to the vector using move semantics, and another one that inserts a list of elements into the vector where the list of elements is given as an initializer_list. The initializer_list feature is discussed in Chapter 9.

> push_back() and insert() take const references to elements, allocate memory as needed to store the new elements, and store copies of the element arguments. C++11 introduces both a push_back() and an insert() method that use move semantics to move ownership of the object to the vector instead of copying the object.

You can remove elements from any point in the vector with erase() and you can remove all elements with clear(). There are two forms of erase(): single element and range specified by an iterator.

If you want to remove a number of elements that satisfy a certain condition, one solution would be to write a loop iterating over all the elements and erasing every element that matches the condition. However, this solution has quadratic complexity, discussed in Chapter 2, which is very bad for performance. In this case, the quadratic complexity can be avoided by using the remove-erase-idiom, which has a linear complexity. The remove-erase-idiom is discussed in Chapter 13.

Here is a small program that demonstrates the methods for adding and removing elements. It uses a helper function printVector() that prints the contents of the vector to cout, but whose implementation is not shown here because it uses algorithms covered in the next chapters. The example also includes demonstrations of the following versions of insert():

- `insert(const_iterator pos, const T& x);` — the value x will be inserted at position pos.
- `insert(const_iterator pos, size_type n, const T& x);` — the value x will be inserted n times at position pos.
- `insert(const_iterator pos, InputIterator first, InputIterator last);` — the elements in the range first, last are inserted at position pos.

```
vector<int> vectorOne = {1, 2, 3, 5};
vector<int> vectorTwo;
// Oops, we forgot to add 4. Insert it in the correct place.
vectorOne.insert(vectorOne.begin() + 3, 4);
// Add elements 6 through 10 to vectorTwo.
for (int i = 6; i <= 10; i++)
{
    vectorTwo.push_back(i);
}
printVector(vectorOne);
printVector(vectorTwo);
// Add all the elements from vectorTwo to the end of vectorOne.
vectorOne.insert(vectorOne.end(), vectorTwo.begin(), vectorTwo.end());
printVector(vectorOne);
// Now erase the numbers 2 through 5 in vectorOne.
vectorOne.erase(vectorOne.begin() + 1, vectorOne.begin() + 5);
printVector(vectorOne);
// Clear vectorTwo entirely.
vectorTwo.clear();
// And add 100 copies of the value 100.
vectorTwo.insert(vectorTwo.begin(), 10, 100);
// Decide we only want 9 elements.
vectorTwo.pop_back();
printVector(vectorTwo);
```

*Code snippet from VectorAddRemove\AddRemove.cpp*

The output of the program is:

```
1 2 3 4 5
6 7 8 9 10
1 2 3 4 5 6 7 8 9 10
1 6 7 8 9 10
100 100 100 100 100 100 100 100 100 100
```
