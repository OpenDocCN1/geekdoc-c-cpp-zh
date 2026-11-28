which yields a shared_ptr out of the weak_ptr the vector of kids contains. If this modification is not possible — for example, because the last owner of the object released the object in the meantime — lock() yields an empty shared_ptr. In that case, calling operator * or -> would cause undefined behavior.

If you are not sure that the object behind a weak pointer still exists, you have several options:

+   1. You can call expired(), which returns true if the weak_ptr doesn't share an object any longer. This option is equivalent to checking whether use_count() is equal to 0 but might be faster.

+   2. You can explicitly convert a weak_ptr into a shared_ptr by using a corresponding shared_ptr constructor. If there is no valid referenced object, this constructor will throw a bad_weak_ptr exception. This is an exception of a class derived from std::exception, where what() yields "bad_weak_ptr". See Section 4.3.1, page 43, for details about all standard exceptions.

+   3. You can call use_count() to ask for the number of owners the associated object has. If the return value is 0, there is no valid object any longer. Note, however, that you should usually call use_count() only for debugging purposes; the C++ standard library explicitly states: "use_count() is not necessary efficient".

For example:

```
```cpp
try {
    shared_ptr<string> sp(new string("hi")); // create shared pointer
    weak_ptr<string> wp = sp; // create weak pointer out of it
    sp.reset(); // release object of shared pointer
    cout << wp.use_count() << endl; // prints: 0
    cout << boolalpha << wp.expired() << endl; // prints: true
    shared_ptr<string> p(wp); // throws std::bad_weak_ptr
}
catch (const std::exception& e) {
    cerr << "exception: " << e.what() << endl; // prints: bad_weak_ptr
}
```
```

# 5.2.3 Misusing Shared Pointers

Although shared_ptrs improve program safety, because in general resources associated with objects are automatically released, problems are possible when objects are no longer in use. One problem just discussed is "dangling pointers" caused by cyclic dependencies.

As another problem, you have to ensure that only one group of shared pointers owns an object.

The following code will not work:

9 For exceptions, the return value of what() is usually implementation specific. However, the standard specifies to yield "bad_weak_ptr" here. Nevertheless, implementations might not follow this advice; for example, GCC 4.6.1 returned "std::bad_weak_ptr".