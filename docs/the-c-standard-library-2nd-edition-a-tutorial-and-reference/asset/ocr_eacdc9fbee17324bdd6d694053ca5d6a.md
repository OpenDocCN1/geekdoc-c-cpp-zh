lows you to use a derived member function shared_from_this() to create a correct shared_ptr out of this:

```
```cpp
class Person : public std::enable_shared_from_this<Person> {
public:
  ...
  void setParentsAndTheirKids (shared_ptr<Person> m = nullptr,
                               shared_ptr<Person> f = nullptr) {
    mother = m;
    father = f;
    if (m != nullptr) {
      m->kids.push_back(shared_from_this()); // OK
    }
    if (f != nullptr) {
      f->kids.push_back(shared_from_this()); // OK
    }
  }
};
...
```
```

You find the whole resulting program in util/enableshared1.cpp.

Note that you can't call shared_from_this() inside the constructor (well, you can, but the result is a runtime error):

```
```cpp
class Person : public std::enable_shared_from_this<Person> {
public:
  ...
  Person (const string& n,
          shared_ptr<Person> m = nullptr,
          shared_ptr<Person> f = nullptr)
    : name(n), mother(m), father(f) {
    if (m != nullptr) {
      m->kids.push_back(shared_from_this()); // ERROR
    }
    if (f != nullptr) {
      f->kids.push_back(shared_from_this()); // ERROR
    }
  }
};
...
```
```

The problem is that shared_ptr stores itself in a private member of Person's base class, enable_shared_from_this<>, at the end of the construction of the Person.

So, there is absolutely no way to create cyclic references of shared pointers during the construction of the object that initializes the shared pointer. You have to do it in two steps — one way or the other.