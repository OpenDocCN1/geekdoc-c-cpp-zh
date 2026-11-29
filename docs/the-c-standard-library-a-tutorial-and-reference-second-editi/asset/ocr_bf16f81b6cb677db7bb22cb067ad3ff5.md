```
#include <iterator>
BidirectionalIterator prev (BidirectionalIterator pos)
BidirectionalIterator prev (BidirectionalIterator pos, Dist n)
```

+   - Yields the position the bidirectional iterator `pos` would have if moved backward 1 or `n` positions.
+   - `n` may be negative to yield following positions.
+   - `Dist` is type. `std::iterator_traits<BidirectionalIterator>::difference_type`.
+   - Calls `advance (pos, -n)` for an internal temporary object.
+   - Note that `prev()` does not check whether it crosses the `begin()` of a sequence. Thus, it is up to the caller to ensure that the result is valid.

This allows, for example, running over a collection while checking values of the next element:

```
auto pos = coll.begin();
while (pos != coll.end() && std::next(pos) != coll.end()) {
    ...
    ++pos;
}
```

Doing so especially helps because forward and bidirectional iterators do not provide operators + and -. Otherwise, you always need a temporary:

```
auto pos = coll.begin();
auto nextPos = pos;
++nextPos;
while (pos != coll.end() && nextPos != coll.end()) {
    ...
    ++pos;
    ++nextPos;
}
```

or have to restrict code to random-access iterators only:

```
auto pos = coll.begin();
while (pos != coll.end() && pos+1 != coll.end()) {
    ...
    ++pos;
}
```

Don't forget to ensure that there is a valid position before you use it (for this reason, we first check whether pos is equal to coll.end() before we check the next position).

Another application of next() and prev() is to avoid expressions such as ++coll.begin(), to deal with the second element of a collection. The problem is that using ++coll.begin() instead of std::next(coll.begin()) might not compile (see Section 9.2.6, page 440, for details).

A third application of next() is to work with forward_lists and before_begin() (see Section 7.6.2, page 307, for an example).