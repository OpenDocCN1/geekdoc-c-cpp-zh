```
template <typename T, typename Cont, typename Iter>
void insert (Cont& coll, const Iter& pos, const T& value)
{
    Cont tmp(coll);    // copy container and all elements
    try {
        coll.insert(pos,value);    // try to modify the copy
    }
    catch (...) {    // in case of an exception
        coll.swap(tmp);    // - restore original container
        throw;    // - and rethrow the exception
    }
}
```

Note that I wrote "almost," because this function still is not perfect: the swap() operation throws
when, for associative containers, copying the comparison criterion throws. You see, handling excep-
tions perfectly is not easy.

# ## 6.13 Extending the STL

The STL is designed as a framework that may be extended in almost any direction.

# ### 6.13.1 Integrating Additional Types

You can supply your own containers, iterators, algorithms, or function objects, provided that they
meet certain requirements. In fact, the C++ standard library lacks some useful extensions. This
happened because at some point, the committee had to stop introducing new features and concentrate
on perfecting the existing parts; otherwise, the job would never have been completed. That was the
reason, for example, that hash tables were not part of C++98.

Useful extensions can be iterators (see Section 9.6, page 471, or Section 14.3, page 726),
containers (see Section 7.10, page 385), and algorithms (for example, see Section 7.6.2, page 308, or
Section 9.5.1, page 468). Note that all these extensions follow the principle of generic programming:

+   • Anything that behaves like a container is a container.
+   • Anything that behaves like an iterator is an iterator.

Thus, whenever you have a container-like class, you can integrate it into the framework of the STL
by providing the corresponding interface (begin(), end(), some type definitions, etc.). If you
can't add members to such a class, you can still provide a wrapper class that provides corresponding
iterators.

Note, however, that some container-like objects do not fit into the concept of the STL. For exam-
ple, the fact that STL containers have a begin and an end makes it hard for circular container types,
such as a ring buffer, to fit in the STL framework.

Section 7.1.2, page 254, lists all common container operations and marks those that are required
for STL containers. Note, however, that this doesn't mean that you have to fit in the STL framework