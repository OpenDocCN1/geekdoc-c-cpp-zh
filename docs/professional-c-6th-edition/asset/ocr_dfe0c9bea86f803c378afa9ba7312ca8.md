or a list, which are able to grow dynamically to accommodate new elements. An array is perfect for such fixed-sized collections, and it has a bit less overhead compared to a `vector`; it's basically a thin wrapper around standard C-style arrays. There are a number of advantages in using `arrays` instead of standard C-style arrays: they always know their own size and do not automatically get cast to a pointer to avoid certain types of bugs. Also, `arrays` do not provide insertion or deletion; they have a fixed size. The advantage of having a fixed size is that allows an `array` to be allocated on the stack, rather than always demanding access to the free store that `vector` does. Access to elements is very fast (constant time), just as with `vectors`.

NOTE The `vector`, `list`, `forward_list`, `deque`, and `array` containers are called sequential containers because they store a sequence of elements.

# Sequential Views

The Standard Library provides two sequential views: `span` and `mdspan`.

# span

A `span`, defined in `<span>`, represents a view on a contiguous sequence of data. It can be either a read-only view or a view with read/write access to the underlying elements. A `span` allows you to write a single function that can work with data coming from, for example, `vectors`, `arrays`, C-style arrays, and so on. Chapter 18 discusses `span` in more detail.

NOTE When writing a function accepting, for example, a `const vector<T>&`, consider accepting a `span<const T>` instead, so the function can work with views and subviews of data sequences coming from `vectors`, arrays, C-style arrays, and more.

# mdspan

An `mdspan`, defined in `<mdspan>`, is similar to a `span` but represents a multidimensional view on a contiguous sequence of data. Just as a `span`, it can be a read-only view or a view with read/write access to the underlying elements. Chapter 18 discusses `mdspan` in more detail.

# Container Adapters

The Standard Library provides three nonassociative container adapters: `queue`, `priority_queue`, and `stack`.

# queue

The name `queue` comes directly from the definition of the English word _queue_, which means a line of people or objects. The `queue` container is defined in `<queue>` and provides standard _first in, first_