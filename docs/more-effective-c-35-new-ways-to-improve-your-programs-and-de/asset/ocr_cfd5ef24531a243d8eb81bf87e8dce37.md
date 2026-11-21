```
template<class T>
class SmartPtr {
  // pointer objects
public:
  SmartPtr(T* realPtr = 0); // create a smart ptr to an
                            // object given a dumb ptr to
                            // it; uninitialized ptrs
                            // default to 0 (null)

  SmartPtr(const SmartPtr& rhs); // copy a smart ptr
  ~SmartPtr();                   // destroy a smart ptr

  // make an assignment to a smart ptr
  SmartPtr& operator=(const SmartPtr& rhs);

  T* operator->() const;         // dereference a smart ptr
                                   // to get at a member of
                                   // what it points to

  T& operator*() const;          // dereference a smart ptr

private:
  T* pointee;                    // what the smart ptr
                                   // points to
};

```

The copy constructor and assignment operator are both shown public here. For smart pointer classes where copying and assignment are not allowed, they would typically be declared private. The two dereferencing operators are declared `const`, because dereferencing a pointer doesn't modify it (though it may lead to modification of what the pointer points to). Finally, each smart pointer-to-T object is implemented by containing a dumb pointer-to-T within it. It is this dumb pointer that does the actual pointing.

Before going into the details of smart pointer implementation, it's worth seeing how clients might use smart pointers. Consider a distributed system in which some objects are local and some are remote. Access to local objects is generally simpler and faster than access to remote objects, because remote access may require remote procedure calls or some other way of communicating with a distant machine.

For clients writing application code, the need to handle local and remote objects differently is a nuisance. It is more convenient to have all objects appear to be located in the same place. Smart pointers allow a library to offer this illusion:

```
template<class T>
class DBPtr {                   // template for smart ptrs
public:                         // to objects in a
                                // distributed DB
  DBPtr(T* realPtr = 0);        // create a smart ptr to a
                                // DB object given a local
                                // dumb pointer to it

```