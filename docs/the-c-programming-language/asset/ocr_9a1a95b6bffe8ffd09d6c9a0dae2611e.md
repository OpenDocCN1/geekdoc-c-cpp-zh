The basic tools available for writing exception-safe code are:

+   - The `try`-block (§13.5).
+   - The support for the “Resource Acquisition Is Initialization” technique (§13.3).

The general principles to follow are

+   - Never let go of a piece of information before its replacement is ready for use.
+   - Always leave objects in valid states when throwing or rethrowing an exception.

That way, we can always back out of an error situation. The practical difficulty in following these principles is that innocent-looking operations (such as `<`, `=`, and `sort()`) might throw exceptions. Knowing what to look for in an application takes experience.

When you are writing a library, the ideal is to aim at the strong exception-safety guarantee (§13.2) and always to provide the basic guarantee. When writing a specific program, there may be less concern for exception safety. For example, if I write a simple data analysis program for my own use, I’m usually quite willing to have the program terminate in the unlikely event of memory exhaustion.

Correctness and basic exception safety are closely related. In particular, the techniques for providing basic exception safety, such as defining and checking invariants (§13.4), are similar to the techniques that are useful to get a program small and correct. It follows that the overhead of providing the basic exception-safety guarantee (§13.2) – or even the strong guarantee – can be minimal or even insignificant.

# ### 13.6.1 A Simple vector

A typical implementation of **vector** (§4.4.1, §31.4) will consist of a handle holding pointers to the first element, one-past-the-last element, and one-past-the-last allocated space (§31.2.1) (or the equivalent information represented as a pointer plus offsets):

![](bbox=[0.26, 0.568, 0.765, 0.657])

In addition, it holds an allocator (here, **alloc**), from which the **vector** can acquire memory for its elements. The default allocator (§34.4.1) uses **new** and **delete** to acquire and release memory.

Here is a declaration of **vector** simplified to present only what is needed to discuss exception safety and avoidance of resource leaks:

```
```cpp
template<class T, class A = allocator<T>>
class vector {
private:
    T* elem;    // start of allocation
    T* space;   // end of element sequence, start of space allocated for possible expansion
    T* last;    // end of allocated space
    A alloc;    // allocator
};
```
```