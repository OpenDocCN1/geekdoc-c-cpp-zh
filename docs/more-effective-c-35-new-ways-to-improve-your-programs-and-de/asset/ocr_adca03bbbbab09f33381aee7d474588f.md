```
const string& LargeObject::field1() const
{
    // declare a pointer, fakeThis, that points where this
    // does, but where the constness of the object has been
    // cast away
    LargeObject * const fakeThis =
        const_cast<LargeObject*>(this);

    if (field1Value == 0) {
        fakeThis->field1Value =   // this assignment is OK,
            // because what fakeThis
            // points to isn't const
            the appropriate data
            from the database;
    }

    return *field1Value;
}
```

This function employs a const_cast (see Item 2) to cast away the constness of *this. If your compilers don't support const_cast, you can use an old C-style cast:

```
// Use of old-style cast to help emulate mutable
const string& LargeObject::field1() const
{
    LargeObject * const fakeThis = (LargeObject* const)this;
    ...          // as above
}
```

Look again at the pointers inside LargeObject. Let's face it, it's tedious and error-prone to have to initialize all those pointers to null, then test each one before use. Fortunately, such drudgery can be automated through the use of smart pointers, which you can read about in Item 28. If you use smart pointers inside LargeObject, you'll also find you no longer need to declare the pointers mutable. Alas, it's only a temporary respite, because you'll wind up needing mutable once you sit down to implement the smart pointer classes. Think of it as conservation of inconvenience.

# Lazy Expression Evaluation

A final example of lazy evaluation comes from numerical applications. Consider this code:

```
template<class T>
class Matrix { ... };    // for homogeneous matrices

Matrix<int> m1(1000, 1000);   // a 1000 by 1000 matrix
Matrix<int> m2(1000, 1000);   // ditto
...
Matrix<int> m3 = m1 + m2;   // add m1 and m2
```