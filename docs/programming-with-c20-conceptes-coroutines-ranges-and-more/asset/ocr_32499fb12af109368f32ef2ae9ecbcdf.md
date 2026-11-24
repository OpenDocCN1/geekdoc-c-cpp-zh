# 3.4 A range algorithm

A range algorithm is an algorithm specialized to operate on a range. In C++20, we have specializations for ranges for a lot of the algorithms that existed before C++20. However, as of C++20, not all algorithms from, for example, <algorithm> are range-ready. Nor are the algorithms in the <numeric> rangified in C++20.

We need to specifically use the range version of an algorithm by using the version in the namespace std::ranges. We will later see an overview of the different new namespaces.

One reason is that some range algorithms are not drop-in replacements. They come with different complexity or execution parameters.

There is one other important thing about range algorithms. They are executed immediately. This is of significance because views, which we will look at next, aren't.

# 3.4.1 Projections for range algorithms

A powerful new feature of the rangified algorithms is their projection parameter. You can see them like a transform built into the algorithm.

Suppose we have some data structure like Book in Listing 3.15. The data structure has several data members and a bunch of items of this data structure are stored in a std::vector.

```
```cpp
struct Book {
    std::string title;
    std::string isbn;
};

std::vector<Book> books{
    {"Functional Programming in C++", "978-3-20-148410-0"},
    {"Effective C++", "978-3-16-148410-0"};
};
```
```

Our task is to sort this vector using one member as a key. Say title in this case. I know this is not complicated, but a very boring task. The result tends to be either verbose or hides the intent.