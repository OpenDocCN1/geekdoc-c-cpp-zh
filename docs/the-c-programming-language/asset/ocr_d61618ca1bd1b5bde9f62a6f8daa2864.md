structure those iterators point into. Iterators exist primarily to isolate algorithms from the data structure on which they operate, and vice versa.

# 32.3 Policy Arguments

Most standard-library algorithms come in two versions:

+   - A “plain” version that performs its action using conventional operations, such as `<` and `==`
+   - A version that takes key operations as arguments

For example:

```
```cpp
template<class Iter>
void sort(Iter first, Iter last)
{
    // ... sort using e1<e2 ...
}

template<class Iter, class Pred>
void sort(Iter first, Iter last, Pred pred)
{
    // ... sort using pred(e1,e2) ...
}
```
```

This greatly increases the flexibility of the standard library and its range of uses. The usual two versions of an algorithm can be implemented as two (overloaded) function templates or as a single function template with a default argument. For example:

```
```cpp
template<typename Ran, typename Pred = less<Value_type<Ran>>>  // use a default template argument
sort(Ran first, Ran last, Pred pred ={})
{
    // ... use pred(x,y) ...
}
```
```

The difference between having two functions and having one with a default argument can be observed by someone taking pointers to functions. However, thinking of many of the variants of the standard algorithms as simply “the version with the default predicate” roughly halves the number of template functions you need to remember. In some cases, an argument could be interpreted as either a predicate or a value. For example:

```
```cpp
bool pred(int);

auto p = find(b,e,pred);  // find element pred or apply predicate pred()? (the latter)
```
```

In general, a compiler cannot disambiguate such examples, and programmers would get confused even in the cases where the compiler could disambiguate.

To simplify the task for the programmer, the if suffix is often used to indicate that an algorithm takes a predicate. The reason to distinguish by using two names is to minimize ambiguities and confusion. Consider:

```
```cpp
using Predicate = bool(*)(int);
```
```