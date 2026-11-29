| | **insert_iterator< C > Operations (continued) (Siso.24.5.2)** | | |
| :--- | :--- | :--- | :--- |
| ++p | Make p point to the next element; the value is p’s new value | | |
| p++ | Make p point to the next element; the value is p’s old value | | |
| \*p=x | Insert x before p | | |
| \*p++=x | Insert x before p, then increment p | | |

The front\_insert\_iterator and back\_insert\_iterator differ in that their constructors don't require an iterator. For example:

```
vector<string> v;
back_insert_iterator<v> p;
```

You cannot read through an inserter.

# 33.2.3 Move Iterator

A move iterator is an iterator where reading from the pointed-to element moves rather than copies. We usually make a move iterator from another iterator using a helper function:

| | **Move Iterator Construction Function** | | |
| :--- | :--- | :--- | :--- |
| mp=make\_move\_iterator(p) | mp is a move\_iterator pointing to the same element as p; p must be an input iterator | | |

A move iterator has the same operations as the iterator from which it is made. For example, we can do ---p if the move iterator p was made from a bidirectional iterator. A move iterator's operator=(t) simply returns an rvalue reference ($7.7.2) to the element pointed to; std::move(from). For example:

```
vector<string> read\_strings(isstream&);
auto vs = read\_strings(cin);

vector<string> vs2;
copy(vs,back\_inserter(vs2));

vector<string> vs3;
copy(vs2,make\_move\_iterator(back\_inserter(vs3)));
```

This assumes that a container version of std::copy() has been defined.

# 33.3 Range Access Functions

In <iterator>, the standard library provides a nonmember begin() and end() functions for containers:

| | **begin( c ) and end( c ) (Siso.24.6.5)** | | |
| :--- | :--- | :--- | :--- |
| p=begin(c) | p is an iterator for the first element of c; c is a built-in array or has c.begin() | | |
| p=end(c) | p is an iterator for the one-past-the-end of c; c is a built-in array or has c.end() | | |

These functions are very simple: