```
Here is the output of the whole program:
```text
 6 5 4 3 2 1 1 2 3 4 5 6
 6 5 4 2 1 1 2 4 5 6
  number of removed elements: 2
 6 5 4 2 1 1 2 4 5 6
```

```

If you really want to remove elements in one statement, you can call the following statement:

```
```c++
coll.erase(remove(coll.begin(), coll.end(),
                  3),
           coll.end());
```
```

Why don’t algorithms call erase() by themselves? This question highlights the price of the flexibility of the STL. The STL separates data structures and algorithms by using iterators as the interface. However, iterators are an abstraction to represent a position in a container. In general, iterators do not know their containers. Thus, the algorithms, which use the iterators to access the elements of the container, can’t call any member function for it.

This design has important consequences because it allows algorithms to operate on ranges that are different from “all elements of a container.” For example, the range might be a subset of all elements of a collection. The range might even be a container that provides no erase() member function (an array is an example of such a container). So, to make algorithms as flexible as possible, there are good reasons not to require that iterators know their container.

Note that often it is not necessary to remove the “removed” elements. Often, it is no problem to use the returned new logical end instead of the real end of the container. In particular, you can call all algorithms with the new logical end.

# 6.7.2 Manipulating Associative and Unordered Containers

Manipulation algorithms—those that remove elements and those that reorder or modify elements—have another problem when you try to use them with associative or unordered containers: Associative and unordered containers can’t be used as a destination. The reason is simple: If they would work for associative or unordered containers, modifying algorithms could change the value or position of elements, thereby violating the order maintained by the container (sorted for associative containers or according to the hash function for unordered containers). In order to avoid compromising the internal order, every iterator for an associative and unordered container is declared as an iterator for a constant value or key. Thus, manipulating elements of or in associative and unordered containers results in a failure at compile time.¹⁰

This problem also prevents you from calling removing algorithms for associative containers, because these algorithms manipulate elements implicitly. The values of “removed” elements are overwritten by the following elements that are not removed.

Now the question arises: How does one remove elements in associative containers? Well, the answer is simple: Call their member functions! Every associative and unordered container provides

¹⁰ Unfortunately, some systems provide really bad error handling. You see that something went wrong but have problems finding out why.