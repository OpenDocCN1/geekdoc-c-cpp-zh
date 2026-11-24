

well as the std::back_inserter followed by a lambda that multiplies the provided element by two.

The vector, results, is then used in a range-based for-loop that prints out all the odd numbers.

Aside from a couple of algorithms we need to know from the STL, this code creates two intermediate vectors. This makes two names we have to come up with, good names. Additionally, these vectors do allocate memory. In real-world code, the odd-filter and the multiplication could be more distributed, making it hard to see the relationship.

While STL algorithms are a great thing, they are not composable, which leads to code as in Listing 3.9 on page 112. In general, STL algorithms are hard to compose. Ranges address this, as we see in the next example, Listing 3.10.

```cpp
std::vector<int> numbers(2, 3, 4, 5, 6);  A

B
auto results =
numbers | std::views::filter(is_odd) |
std::views::transform([](int n) { return n * 2; });

C
for(int n : results) { std::cout << n << ' '; }
```

We can see that A is unchanged. Now, numbers is also the only declared vector in this code. After declaring numbers, we see in B the use of ranges. The syntax might be familiar. It looks like the pipe operation under Unix. First, numbers is piped into filter, which filters out the odd numbers. The result is then piped into transform, which does the multiplication. This code is so much better than the previous version. No intermediate vectors. No names that may distract others. The two operations, filter and transform, are there in a single statement. Thanks to the other motivation of ranges, fewer code duplications mentioned in §3.1.1 on page 107, the code is immediately very readable, even without deep knowledge about the STL.

To be able to use ranges, we need some terminology presented below, which will help clarify issues and prevent misunderstandings in what follows.

## 3.2 The who is who of ranges

With ranges, we get some new terminology which, at this point, we will look at such that later we have the same understanding of what I'm referring to.

## 3.3 A range

A `range` is a type with an iterator pair consisting of a begin and end function:

```cpp
struct Range {
    T begin();
    T end();
};
```

The code in Listing 3.11 is a classical iterator pair. For at least some ranges, we need something slightly different. The above range models a finite range. Here we usually compare begin and end for equality, and stop the iterations once that condition is true. For an infinite range, which is possible with ranges, the end type is usually a different one than that for begin. The STL brings us a new type for convenience, `std::default_sentinel_t`:

```cpp
struct Range {
    T begin();
    std::default_sentinel_t end();
};
```

You can see `std::default_sentinel_t` as a tag type which simply enables end to have a type and catch the correct overload of operator== later on.

### 3.3.1 What is a `common_range`?

Ranges, as we established them in §3.3, consists of an end member function that provides a sentinel. A `common_range`, on the other hand, is a range where `begin(r)` and `end(r)` return the same type. This implies that a `common_range`'s end does not return a sentinel. All classic iterators are a common_range. Most STL types have a common_range constructor.

Have a look at Listing 3.13. This example shows a use of C++20's ranges together with std::accumulate, a not yet rangified algorithm.

```cpp
auto v = std::vector{3, 5, 6, 7, 9};
auto rng =
    v | std::views::take_while([](int x) { return x > 5; });
const auto res = std::accumulate(rng.begin(), rng.end(), 0);
std::cout << res << '\n';
```

This code, while seeming plausible, does not compile. The reason is that take_while returns a C++20 range with a sentinel type for end. However, std::accumulate expects a common_range. In these cases, we need to use std::views::common to help us in creating a common_range from a C++20 range, as shown in Listing 3.14.

```cpp
auto v = std::vector{3, 5, 6, 7, 9};
auto rng =
    v |
    std::views::take_while([](int x) { return x > 5; });
    // View with harmonized iterator types
std::views::common ;
auto res = std::accumulate(rng.begin(), rng.end(), 0);
std::cout << res << '\n';
```

Here we can see that all we need to do is to pipe the result of take_while into std::views::common.

### 3.3.2 A sized_range

A sized_range knows its size in constant time, using the size member function.

## 3.4 A range algorithm

A range algorithm is an algorithm specialized to operate on a range. In C++20, we have specializations for ranges for a lot of the algorithms that existed before C++20. However, as of C++20, not all algorithms from, for example, <algorithm> are range-ready. Nor are the algorithms in the <numeric> rangified in C++20.

We need to specifically use the range version of an algorithm by using the version in the namespace std::ranges. We will later see an overview of the different new namespaces.

One reason is that some range algorithms are not drop-in replacements. They come with different complexity or execution parameters.

There is one other important thing about range algorithms. They are executed immediately. This is of significance because views, which we will look at next, aren't.

### 3.4.1 Projections for range algorithms

A powerful new feature of the rangified algorithms is their projection parameter. You can see them like a transform built into the algorithm.

Suppose we have some data structure like Book in Listing 3.15. The data structure has several data members and a bunch of items of this data structure are stored in a std::vector.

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

Our task is to sort this vector using one member as a key. Say title in this case. I know this is not complicated, but a very boring task. The result tends to be either verbose or hides the intent.

```cpp
std::sort(books.begin(),
           books.end(),
           [](const auto& a, const auto& b) {
               return a.title < b.title;
           });
```

Of course, we can move the lambda out of std::sort and give that thing a name. That makes the intent clear, but we have now made the lambda accessible, which is not what we want. Plus, we need to come up with a name and not forget, write and read a bunch of code.

Have a look at the C++20 version where we invoke std::ranges::sort using a projection onto the Book title, &Book::title without needing to hand-roll a lambda. We can pass this directly to the sorting algorithm, along with an ordering, defaulting to less as follows:

```cpp
std::ranges::sort(books, {}, &Book::title);
```

Of course, we are free to provide another comparison operation instead of the defaulted std::less.

## 3.5 A view into a range

Thanks to a component called a view, ranges are cheap, fast, and can reduce memory allocations. You may already know a view type from C++17. There we have std::string_view. The typename already carries the name, yet this datatype has nothing to do with ranges. Despite that, the basic idea is the same, a cheap view to some data. While std::string_view is specialized for strings, the views from ranges are generic.

![](img/803936c2944ddb5f3b4ce388d7d44814_117_0.png)

![](img/803936c2944ddb5f3b4ce388d7d44814_118_0.png)

Figure 3.1: The pull model as shown in Listing 3.10 on page 113. First transform pulls a number from filter which itself fetches the number from the variable numbers.

> Because std::string_view comes with different constructors it can be constructed from C-style strings, std::string, or a pointer and length.
> With the usual candidates, we can access the data with data and the length with size. Of course, a std::string_view is usable in a range-based for-loop.

A view pulls the data only when needed making a view a lazy range that is cheap to create. It must have move construction, move assignment, and destruction with a constant time. So all these methods should have O(1). Optionally a view can have a copy constructor and copy assignment operator if they satisfy O(1) as well. The primary goal of views is to be cheap and fast such that all operations have a constant time. Sometimes people refer to this as the pull model because the data is pulled when needed. Figure 3.1 illustrates the pull with a short pipeline.

The most important thing about views comes with the name. They are only views of some other data. A view doesn't own its elements! We have to ensure that the data a view uses lives longer than the view itself. Otherwise, we have UB.

## 3.6 A range adaptor

The last ingredient ranges need are range adaptors. Their purpose is to transform ranges into views, and by that allow us to create the nice function programming style pipelines we have already seen in Listing 3.10 on page 113. There we already saw the first range adaptors in the form of filter and transform.

Although the pipe syntax is the most frequently used, there is another way. We can create range adaptors like objects and pass them to each other. Passing the desired range directly is possible:

