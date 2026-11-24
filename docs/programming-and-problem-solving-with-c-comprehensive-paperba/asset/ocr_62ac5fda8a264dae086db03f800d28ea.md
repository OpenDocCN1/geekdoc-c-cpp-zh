What we need is a parameter-passing mechanism that is as efficient as pass by reference, but as safe as pass by value. C++ provides such a mechanism by allowing us to specify a reference parameter as being constant. It is, therefore, important that we bring the constant reference parameter mechanism to bear on our template function definitions. For example, the following code shows how we should implement the `GList` insert operation, with the changes highlighted:

```
template<class ItemType>
void GList<ItemType>::Insert(const ItemType& item)
{
    data[length] = item;
    length++;
}
```

All that we have to do to convert a value parameter to a constant reference is precede the type name with const and follow it with the & character. Is that the only difference? Are the value parameter and the constant reference equivalent? Definitely not! Within the function, the constant reference parameter really is a constant—you cannot assign a new value to it. This stands in contrast to the value parameter, which is a variable within the function. Because a value parameter contains a copy of its argument, we can assign a new value to it or modify its contents without affecting the argument.

Constant reference parameters cannot be changed in any way. In addition to the restriction that we cannot assign a new value to a constant reference, when the type of the parameter is a class, we are not allowed to apply its transformer (mutator) methods. We can call only observer functions for an object passed as a constant reference. Recall from Chapter 12 that we append const to the headings of functions that do not change the values within an object. When an object is passed to a constant reference parameter, those are the only functions the compiler permits us to call on that object. It issues an error message if we try to call any of the object's nonconstant functions.

# Organization of Program Code

When working with template classes, we must change the ground rules regarding the file(s) into which we put the source code. Previously, we placed the class declaration into a header file called `list.h` and the member function definitions into an implementation file called `list.cpp`. As a result, `list.cpp` could be compiled into object code independently of any client code. This strategy won't work with templates. The compiler cannot instantiate a template unless it knows the argument to the template, and this argument is located in the client code. Different compilers have different mechanisms to solve this problem.

The C++ standard itself defines a solution in the form of a new keyword, `export`, that is used at the beginning of a template declaration to indicate that the compiler should encode additional information to allow clients to specialize the template without having access to the definition's source code. Unfortunately, `export` has been implemented in only a few compilers to date. For now, to keep code portable, we must resort to other means.

A general solution that works with any compiler is to compile to compile to the client code and the class definition at the same time. With our `GList` template, one technique is to dispense with an implementation file `glist.cpp`, and instead place the template class declarations and member function definitions in the same file, `glist.h`. Another technique is to retain two distinct files, `glist.h` and `glist.cpp`, but place the directive #include "glist.cpp"