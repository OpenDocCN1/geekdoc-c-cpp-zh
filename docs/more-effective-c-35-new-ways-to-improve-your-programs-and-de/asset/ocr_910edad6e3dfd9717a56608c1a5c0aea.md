Finally, RCPtr's pointer-emulating operators are part of the smart pointer boilerplate you can read about in Item 28:

```
template<class T>
T* RCPtr<T>::operator->() const { return pointee; }

template<class T>
T& RCPtr<T>::operator*() const { return *pointee; }
```

# Putting it All Together

Enough! Finally! At long last we are in a position to put all the pieces together and build a reference-counted String class based on the reusable RCOObject and RCPtr classes. With luck, you haven't forgotten that that was our original goal.

Each reference-counted string is implemented via this data structure:

![](bbox=[0.15, 0.365, 0.85, 0.555])

The classes making up this data structure are defined like this:

```
template<class T>
// template class for smart
// pointers-to-T objects; T
// must inherit from RCOObject
class RCPtr {
 public:
  RCPtr(T* realPtr = 0);
  RCPtr(const RCPtr& rhs);
  ~RCPtr();

  RCPtr& operator=(const RCPtr& rhs);

  T* operator->() const;
  T& operator*() const;

 private:
  T* pointee;

  void init();
};
```