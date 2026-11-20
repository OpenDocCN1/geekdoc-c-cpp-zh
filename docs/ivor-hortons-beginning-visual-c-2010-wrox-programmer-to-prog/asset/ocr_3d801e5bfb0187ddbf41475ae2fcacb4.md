You could implement the copy constructor as follows:

```
CBox::CBox(const CBox& initB)
{
    m_Length = initB.m_Length;
    m_Width = initB.m_Width;
    m_Height = initB.m_Height;
}
```

This definition of the copy constructor assumes that it appears outside of the class definition. The constructor name is therefore qualified with the class name using the scope resolution operator. Each data member of the object being created is initialized with the corresponding member of the object passed as an argument. Of course, you could equally well use the initialization list to set the values of the object.

This case is not an example of when you need to write a copy constructor. As you have seen, the default copy constructor works perfectly well with CBox objects. I will get to *why* and *when* you need to write your own copy constructor in the next chapter.

# C++/CLI PROGRAMMING

The C++/CLI programming language has its own `struct` and `class` types. In fact, C++/CLI allows the definition of two different `struct` and `class` types that have different characteristics: `value struct` types and `value class` types, and `ref struct` types and `ref class` types. Each of the two-word combinations, `value struct`, `ref struct`, `value class`, and `ref class`, is a keyword and distinct from the keywords `struct` and `class`; `value` and `ref` are not, by themselves, keywords. As in native C++, the only difference between a struct and a class in C++/CLI is that members of a struct are public by default, whereas members of a class are private by default. One essential difference between value classes (or value structs) and reference classes (or ref structs) is that variables of value class types contain their own data, whereas variables to access reference class types must be handles, and therefore contain an address.

Note that member functions of C++/CLI classes cannot be declared as `const`. Another difference from native C++ is that the this pointer in a non-static function member of a value class type `T` is an interior pointer of type `interior_ptr<T>`, whereas the `this` pointer in a ref class type `T` is a handle of type `T^`. You need to keep this in mind when returning the `this` pointer from a C++/CLI function or storing it in a local variable. There are three other restrictions that apply to both value classes and reference classes:

+   > A value class or ref class cannot contain fields that are native C++ arrays or native C++ class types.

+   > Friend functions are not allowed.

+   > A value class or ref class cannot have members that are bit-fields.

You have already heard back in Chapter 2 that the fundamental type names such as type `int` and type `double` are shorthand for value class types in a CLR program. When you declare a data item of a value class type, memory for it will be allocated on the stack, but you can create value class objects