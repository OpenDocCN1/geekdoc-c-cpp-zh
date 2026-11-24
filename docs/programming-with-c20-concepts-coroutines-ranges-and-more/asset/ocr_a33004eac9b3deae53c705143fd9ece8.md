ments during construction, the captures of which are not available in an unevaluated context.

# ## 7.4 Lambdas in generic code

Now, a book publisher might do more than just books. They also publish magazines and other material, all with an ISBN. As they are different publishing types, we like to have different types for them. Instead of having just Book, we like to also have say Magazine:

```
```cpp
struct Magazine {
    std::string name;
    std::string isbn;
};
```
```

With that additional type, a new use-case is to have a more generic map that works with Book and Magazine such that the following code works.

```
```cpp
const Book effectiveCpp{"Effective C++", "978-3-16-148410-0"};
const Book fpCpp{"Functional Programming in C++",
                 "978-3-20-148410-0"};

const Magazine ix{"IX", "978-3-16-148410-0"};
const Magazine overload{"overload", "978-3-20-148410-0"};

const Price normal{34.95};
const Price reduced{24.95};

MapSortedByIsbn<Book, Price> book2Price{{effectiveCpp, normal},
                                         {fpCpp, normal}};
MapSortedByIsbn<Magazine, Price> magazine2Price{
    {ix, reduced},
    {overload, normal}
};
```
```

Making the code in Listing 7.11 possible requires some updates to MapBookSortedByIsbn as it currently only works with books. To make MapBookSortedByIsbn more