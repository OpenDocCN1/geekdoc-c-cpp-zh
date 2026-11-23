The advantages of function objects over global functions are more intricate. There are two main benefits:

+   > Objects can retain information in their data members between repeated calls to their function call operators. For example, a function object might be used to keep a running sum of numbers collected from each call to the function call operator.
+   > You can customize the behavior of a function object by setting data members. For example, you could write a function object to compare an argument to the function call operator against a data member. This data member could be configurable so that the object could be customized for whatever comparison you want.

Of course, you could implement either of the preceding benefits with global or static variables. However, function objects provide a cleaner way to do it, and using global or static variables might cause problems in a multithreaded application. The true benefits of function objects are demonstrated with the Standard Library in Chapter 18.

By following the normal method overloading rules, you can write as many operator()s for your classes as you want. For example, you could add an operator() to the FunctionObject class that takes an std::string_view:

```
int operator()( int param );
void operator() ( std::string_view str );
```

The function call operator can also be used to provide subscripting for multi-dimensional arrays. Simply write an operator() that behaves like operator[] but allows for more than one index. The only minor annoyance with this technique is that you have to use () to index instead of [], as in myArray( 3, 4 ) = 6;

# OVERLOADING THE DEREFERENCING OPERATORS

You can overload three dereferencing operators: *, ->, and ->*. Ignoring ->* for the moment (I'll come back to it later, consider the built-in meanings of * and ->. The * operator dereferences a pointer to give you direct access to its value, while -> is shorthand for a * dereference followed by a . member selection. The following code shows the equivalences:

```
SpreadsheetCell* cell = new SpreadsheetCell;
(*cell).set(5); // Dereference plus member selection
cell->set(5); // Shorthand arrow dereference and member selection together
```

You can overload the dereferencing operators for your classes in order to make objects of the classes behave like pointers. The main use of this capability is for implementing smart pointers, introduced in Chapter 1. It is also useful for iterators, which the Standard Library uses extensively. Iterators are discussed in Chapter 17. This chapter teaches you the basic mechanics for overloading the relevant operators in the context of a simple smart pointer class template.