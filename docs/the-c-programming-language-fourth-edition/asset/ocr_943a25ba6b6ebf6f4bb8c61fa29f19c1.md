C++ garbage collectors have traditionally been _conservative collectors_; that is, they do not move objects around in memory and have to assume that every word in memory might contain a pointer.

Conservative garbage collection is more efficient than it is reputed to be, especially when a program doesn’t generate much garbage, but **declare_no_pointers()** can make it _very_ efficient by safely eliminating large parts of memory from consideration. For example, we might use **declare_no_pointers()** to tell the collector where our photographic images are in an application, so as to allow the collector to ignore potentially gigabytes of non-pointer data.

A programmer can inquire which rules for pointer safety and reclamation are in force: **enum class pointer_safety {relaxed, preferred, strict };**

```
ptg10564057
```

```
pointer_safety get_pointer_safety();
```

> The standard says (§iso.3.7.4.3): “a pointer value that is not a safely-derived pointer value is an invalid pointer value unless the referenced complete object is of dynamic storage duration and has previously been declared reachable ... the effect of using an invalid pointer value (including passing it to a deallocation function) is undefined.”

The enumerators mean:

+   - **relaxed**: Safely-derived and not safely-derived pointers are treated equally (as in C and C++98). Collect every object that does not have a safely derived or traceable pointer to it.

+   - **preferred**: Like _relaxed_, but a garbage collector may be running as a leak detector and/or a detector of dereferences of “bad pointers.”

+   -