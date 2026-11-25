
These functions are short and simple, and obviously efficient: there are no loops, no complicated expressions, and no “suspicious” function calls. If the implementation isn’t clear to you, just have a quick look at the diagrams above. This list iterator is just a pointer to a link with the required operations. Note that even though the implementation (the code) for a list<elem>::iterator is very different from the simple pointer we have used as an iterator for vectors and arrays, the meaning (the semantics) of the operations is identical. Basically, the list iterator provides suitable ++, --, *, ==, and != for a link pointer.

Now look at high() again:

```
template<typename Elem> Elem& highest(list<Elem>& lst) // requires Input Iterator<Elem>() (§19.3.3)
// return an iterator to the element in first..last that has the highest value
{
    Iterator high = first;
    for (Iterator p = first; p!=last; ++p)
        if (*high<*p) high = p;
    return high;
}
```

We can use it for a list:

```
void f()
{
    list<int> lst; for (int x; cin>>x; ) lst.push_front(x);
    list<int>::iterator p = high(lst.begin(), lst.end());
    cout << "the highest value was " << *p << '\n';
}
```

Here, the “value” of the Iterator argument is list<int>::iterator, and the implementation of ++, *, and != has changed dramatically from the array case, but the meaning is still the same. The template function high() still traverses the data (here a list) and finds the highest value. We can insert an element anywhere in a list, so we could use push_front() to add elements at the front just to show that we could. We could equally well have used push_back() as we do for vectors.

## TRY THIS

![](img/aa7147a8c7a0970cf5a25dba4ca89db6_761_0.png)

The standard library vector doesn’t provide push_front(). Why not? Implement push_front() for vector and compare it to push_back().

Now, finally, is the time to ask, “But what if the list is empty?” In other words, “What if lst.begin() == lst.end()?” In that case, “p will be an attempt to dereference the one-beyond-the-last element, lst.end(): disaster! Or – potentially worse – the result could be a random value that might be mistaken for a correct answer.

The last formulation of the question strongly hints at the solution: we can test whether a list is empty by comparing begin() and end() – in fact, we can test whether any STL sequence is empty by comparing its beginning and end:

![](img/aa7147a8c7a0970cf5a25dba4ca89db6_762_0.png)

That’s the deeper reason for having end point one beyond the last element rather than at the last element: the empty sequence is not a special case. We dislike special cases because – by definition – we have to write special-case code for them.

In our example, we could use that like this:

```
list<int>::iterator p = high(lst.begin(), lst.end());
if (p==lst.end()) // did we reach the end
    cout << "The list is empty";
else
    cout << "the highest value is " << *p << '\n';
```

We use testing the return value against end() – indicating “not found” – systematically with STL algorithms.

Because the standard library provides a list, we won’t go further into the implementation here. Instead, we’ll have a brief look at what lists are good for (see exercises 12–14 if you are interested in list implementation details).

## 20.5 Generalizing vector yet again

Obviously, from the examples in §20.3–4, the standard library vector has an iterator member type and begin() and end() member functions (just like list). However, we did not provide those for our vector in Chapter 19. What does it really take for different containers to be used more or less interchangeably in the STL generic programming style presented in §20.3? First, we’ll outline the solution (ignoring allocators to simplify) and then explain it:

```
template<typename T> // requires Element<T>() (§19.3.1)
class vector {
public:
    using size_type = unsigned long;
    using value_type = T;
    using iterator = T*;
    using const_iterator = const T*;

    // ...

    iterator begin();
    const_iterator begin() const;
    iterator end();
    const_iterator end() const;

    size_type size();
};
```

A using declaration creates an alias for a type; that is, for our vector, iterator is a synonym, another name, for the type we chose to use as our iterator: T*. Now, for a vector called v, we can write

```
vector<int>::iterator p = find(v.begin(), v.end(), 32);
```

and

```
for (vector<int>::size_type i = 0; i<v.size(); ++i) cout << v[i] << '\n';
```

The point is that to write that, we don't actually have to know what types are named by iterator and size_type. In particular, the code above, because it is expressed in terms of iterator and size_type, will work with vectors where size_type is not an unsigned long (as it is not on many embedded systems processors) and where iterator is not a plain pointer, but a class (as it is on many popular C++ implementations).

The standard defines list and the other standard containers similarly. For example:

```
template<typename T> // requires Element<T>() (§19.3.3)
class list {
public:
    class Link;
    using size_type = unsigned long;
    using value_type = T;
    class iterator;     // see §20.4.2
    class const_iterator; // like iterator, but not allowing writes to elements
    // ...
    iterator begin();
    const_iterator begin() const;
    iterator end();
    const_iterator end() const;
    size_type size();
    // ...
};
```

That way, we can write code that does not care whether it uses a list or a vector. All the standard library algorithms are defined in terms of these member type names, such as `iterator` and `size_type`, so that they don't unnecessarily depend on the implementations of containers or exactly which kind of container they operate on (see Chapter 21).

As an alternative to saying `C::iterator` for some container `C`, we often prefer `Iterator<C>`. This can be achieved through a simple template alias:

```
template<typename C>
using Iterator = typename C::iterator; // Iterator<C> means typename
                                             // C::iterator
```

The fact that for language-technical reasons we need to prefix `C::iterator` with `typename` to say that `iterator` is a type is part of the reason we prefer `Iterator<C>`. Similarly, we define

```
template<typename C>
using Value_type = typename C::value_type;
```

That way, we can write `Value_type<C>`. These type aliases are not in the standard library, but you can find them in `std_lib_facilities.h`.

Using a declaration as a C++11 notation for and a generalization of what was known in C and C++ as a `typedef` (§A.16).

### 20.5.1 Container traversal

Using size(), we can traverse one of our vectors from its first element to its last. For example:

```
void print1(const vector<double>& v)
{
    for (int i = 0; i<v.size(); ++i)
        cout << v[i] << '\n';
}
```

This doesn't work for lists because list does not provide subscripting. However, we can traverse a standard library vector and list using the simpler range-for loop (§4.6.1). For example:

```
void print2(const vector<double>& v, const list<double>& lst)
{
    for (double x : v)
        cout << x << '\n';

    for (double x : lst)
        cout << x << '\n';
}
```

This works for both the standard library containers and for “our” vector and list. How? The “trick” is that the range-for-loop is defined in terms of begin() and end() functions returning iterators to the first and one beyond the end of our vector elements. The range-for-loop is simply “syntactic sugar” for a loop over a sequence using iterators. When we defined begin() and end() for our vector and list we “accidentally” provided what the range-for needed.

### 20.5.2 auto

When we have to write out loops over a generic structure, naming the iterators can be a real nuisance. Consider:

```
template<typename T> // requires Element<T>()
void user(vector<T>& v, list<T>& lst)
{
    for (vector<T>::iterator p = v.begin(); p!=v.end(); ++p) cout << *p << '\n';
    list<T>::iterator q = find(lst.begin(), lst.end(), T(42));
}
```
