```
    ...  
};

// partial specialization for arrays:
template <typename T> class default_delete<T[]> {
public:
    void operator()(T* p) const;    // calls delete[] p
    ...
};
```

Note that default template arguments automatically also apply to partial specializations.

# Deleters for Other Associated Resources

When the object you refer to requires something other than calling delete or delete[ ], you have to specify your own deleter. Note, however, that the approach to defining a deleter differs slightly from that for shared_ptr. You have to specify the type of the deleter as second template argument. That type can be a reference to a function, function pointer, or function object (see Section 6.10, page 233). If a function object is used, its “function call operator” () should be declared to take a pointer to the object.

For example, the following code prints an additional message before deleting an object with delete:

```
class ClassADeleter
{
public:
    void operator () (ClassA* p) {
        std::cout << "call delete for ClassA object" << std::endl;
        delete p;
    }
};
...
std::unique_ptr<ClassA,ClassADeleter> up(new ClassA());
```

To specify a function or a lambda, you have to either declare the type of the deleter as void(*)(T*) or std::function<void(T*)> or use decltype (see Section 3.11, page 32). For example, to use your own deleter for an array of ints specified as a lambda, this looks as follows:
std::unique_ptr<int,void(*)(int*)> up(new int[10],
      [](int* p) {
          delete[] p;
      });
or