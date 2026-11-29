```
// print actual element
cout << *pos << endl;

// step three elements forward
advance (pos, 3);

// print actual element
cout << *pos << endl;

// step one element backward
advance (pos, -1);

// print actual element
cout << *pos << endl;
}
```

In this program, advance() lets the iterator pos step three elements forward and one element backward. Thus, the output is as follows:

+   1
+   4
+   3

Another way to use advance() is to ignore some input for iterators that read from an input stream. See the example in Section 9.4.3, page 465.

# ## 9.3.2 next() and prev()

Since C++11, two additional helper functions allow you to move to following or previous iterator positions.

```
#include <iterator>
ForwardIterator next (ForwardIterator pos)
ForwardIterator next (ForwardIterator pos, Dist n)
```

+   - Yields the position the forward iterator pos would have if moved forward 1 or n positions.
+   - For bidirectional and random-access iterators, n may be negative to yield previous positions.
+   - Dist is type std::iterator_traits<ForwardIterator>::difference_type.
+   - Calls advance(pos, n) for an internal temporary object.
+   - Note that next() does not check whether it crosses the end() of a sequence. Thus, it is up to the caller to ensure that the result is valid.