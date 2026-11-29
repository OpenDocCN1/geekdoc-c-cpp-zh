How do we supply comparison criteria for **Keys**?

+       -   We can’t hardwire a comparison criterion into the container because the container can’t (in general) impose its needs on the element types. For example, by default, the **map** uses < for comparison, but not all **Keys** have a < that we would want to use.
+       -   We can’t hardwire an ordering criterion into the **Key** type because (in general) there are many different ways of ordering elements based on a key. For example, one of the most common **Key** types is **string** and **string**s can be ordered based on a variety of criteria (e.g., case sensitive and case insensitive).

Consequently, a sorting criterion is not built into the container type or into the element type. In principle, the notion of sorting criteria for a **map** could be represented as:

+       [1]  A template value argument (a **pointer** to a comparison function)
+       [2]  A template type argument to the **map** template determining the type of a comparison object

At first glance, the first solution (pass a comparison object of a specific type) seems simpler. For example:

```
```
template<typename Key, typename V, bool(*)(const Key&, const Key&)>
class map {
public:
    map();
    // ...
};
```
```

This **map** requires a user to supply the comparison as a function:

```
```
bool insensitive(const string& x, const string& y)
{
    // compare case insensitively (e.g., "hello" equals "Hello")
}

map<string,int,insensitive> m;    // compare using insensitive()
```
```

However, this is not very flexible. In particular, the designer of **map** will have to decide whether to compare the (unknown) **Key** type using a pointer to function or a function object of some specific type. Also, because the argument types of the comparison operator must depend on the **Key** type, it can be hard to provide a default comparison criterion.

Consequently, the second alternative (pass the type of the comparison as a template type parameter) is the more common and the one used in the standard library. For example:

```
```
template<typename Key, Class V, typename Compare = std::less<Key>>
class map {
public:
    map() { /* ... */ }                        // use the default comparison
    map(Compare c) :cmp(c) { /* ... */ }       // override the default
    // ...
    Compare cmp {};                            // default comparison
};
```
```

The most common case, comparing using less-than, is the default. If we want a different