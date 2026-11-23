# Things to Remember

+   - References must be bound to a variable when they are declared and the binding cannot be changed.
+   - The advantages of pass-by-reference over pass-by-value
+   - The many uses of const
+   - The many uses of static
+   - The different types of casts in C++
+   - The difference between rvalues and lvalues
+   - How typedefs work
+   - C++11 rvalue references
+   - C++11 move semantics with move constructors and move assignment operators
+   - C++11 type aliasing using the template alias feature
+   - C++11 uniform initialization
+   - C++11 alternative function syntax
+   - C++11 nullptr

# Types of Questions

Asking a candidate to define const and static is a classic C++ interview question. Both keywords provide a sliding scale with which an interviewer can assess an answer. For example, a fair candidate will talk about static methods and static data members. A good candidate will give good examples of static methods and static data members. A great candidate will also know about static linkage and static variables in functions.

The edge cases described in this chapter also come in find-the-bug type problems. Be on the lookout for misuse of references. For example, imagine a class that contains a reference as a data member:

```
class Gwenyth
{
public:
    int& mCaversham;
};
```

Because mCaversham is a reference, it needs to be bound to a variable when the class is constructed. To do that, you'll need to use a constructor initializer. The class could take the variable to be referenced as a parameter to the constructor:

```
class Gwenyth
{
public:
    Gwenyth(int i);
    int& mCaversham;
};
```