# Arguments

Most standard-library algorithms come in two versions:

+   •

A “plain” version that performs its action using conventional operations,
such as < and ==

+   •

A version that takes key operations as arguments

For example:

```
template<class Iter>

void sort(Iter first, Iter last)
{
  // ... sort using e1<e2 ...
}
```

```
template<class Iter, class Pred>

void sort(Iter first, Iter last, Pred pred)
{
  // ... sort using pred(e1,e2) ...
}
```

This greatly increases the flexibility of the standard library and its range of
uses.