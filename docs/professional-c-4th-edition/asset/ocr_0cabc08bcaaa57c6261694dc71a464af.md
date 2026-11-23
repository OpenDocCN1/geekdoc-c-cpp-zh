```
populateContainer(vectorOne);

insert_iterator<set<int>> inserter(setOne, begin(setOne));
copy_if(cbegin(vectorOne), cend(vectorOne), inserter,
    [](int i) { return i % 100; });

copy(begin(setOne), cend(setOne),
    ostream_iterator<int>(cout, " "));
```

Similar to the back_insert_iterator example, you can use the std::inserter() utility function to create an insert_iterator:

```
copy_if(cbegin(vectorOne), cend(vectorOne),
    inserter(setOne, begin(setOne)),
    [](int i) { return i %= 100; });
```

Or, you can use C++17's template argument deduction for constructors:

```
copy_if(cbegin(vectorOne), cend(vectorOne),
    insert_iterator(setOne, begin(setOne)),
    [](int i) { return i %= 100; });
```

# Move Iterators

Chapter 9 discusses move semantics, which can be used to prevent unnecessary copying in cases where you know that the source object will be destroyed after an assignment operation or copy construction. There is an iterator adaptor called std::move_iterator. The dereferencing operator for a move_iterator automatically converts the value to an rvalue reference, which means that the value can be moved to a new destination without the overhead of copying. Before you can use move semantics, you need to make sure your objects are supporting it. The following MoveableClass supports move semantics. For more details, see Chapter 9.

```
class MoveableClass
{
public:
    MoveableClass() {
        cout << "Default constructor" << endl;
    }
    MoveableClass(const MoveableClass& src) {
        cout << "Copy constructor" << endl;
    }
    MoveableClass(MoveableClass&& src) noexcept {
        cout << "Move constructor" << endl;
    }
    MoveableClass& operator=(const MoveableClass& rhs) {
        cout << "Copy assignment operator" << endl;
        return *this;
    }
    MoveableClass& operator=(MoveableClass&& rhs) noexcept {
        cout << "Move assignment operator" << endl;
        return *this;
    }
};
```