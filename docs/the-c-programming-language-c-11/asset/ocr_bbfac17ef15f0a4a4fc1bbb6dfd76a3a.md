| insert_iterator<> Operations (continued) (§iso.24.5.2) |
|---|
| ++p | Make p point to the next element; the value is p's new value |
| p++ | Make p point to the next element; the value is p's old value |
| *p=x | Insert x before p |
| *p++=x | Insert x before p, then increment p |

The front_insert_iterator and back_insert_iterator differ in that their constructors don't require an iterator. For example:

```
vector<string> v;
back_insert_iterator<> p;
```

You cannot read through an inserter.

# 33.2.3 Move Iterator

A move iterator is an iterator where reading from the pointed-to element moves rather than copies. We usually make a move iterator from another iterator using a helper function:

| Move Iterator Construction Function |
|---|
| mp=make_move_iterator(p) | mp is a move_iterator pointing to the same element as p; p must be an input iterator |

A move iterator has the same operations as the iterator from which it is made. For example, we can do --> p if the move iterator p was made from a bidirectional iterator. A move iterator's operator*() simply returns an rvalue reference (§7.7.2) to the element pointed to: std::move(q). For example:

```
vector<string> read_strings(istream&);
auto vs = read_strings(cin);        // I get some strings

vector<string> vs2;
copy(vs.begin(), vs2);              // I copy strings from vs into vs2

vector<string> vs3;
copy(vs2.make_move_iterator(back_inserter(vs3))); // I move strings from vs2 into vs3
```

This assumes that a container version of std::copy() has been defined.

# 33.3 Range Access Functions

In <iterator>, the standard library provides a nonmember begin() and end() functions for containers:

| begin() and end() (§iso.24.6.5) |
|---|
| p=begin(c) | p is an iterator for the first element of c; c is a built-in array or has c.begin() |
| p=end(c) | p is an iterator for the one-past-the-end of c; c is a built-in array or has c.end() |

These functions are very simple: