![](bbox=[0.1, 0.08, 0.9, 0.41])

Figure 1.2 Hierarchy of standard library exceptions

```
template <>
void DenseMatrix<complex>::func() {
/* ... */
}
(1.39)
```

An example where partial template specialisation is used in the code accompanying the book is the member function max_stddev() of the class template MCGatherer in Chapter 7.

# 1.5 Exceptions

In writing a library of classes and functions, it is desirable to have some facility for these to report errors to the client code in a robust manner. For example, in our Matrix classes we may want to implement range checking such that the indexing error in

```
DenseMatrix D(4,5);
int i = 4;
D(i,i) = 1.0;
(1.40)
```

will be caught at runtime, instead of writing a value outside the bounds of allocated memory and possibly causing the program to crash (or at the very least exhibit unintended behaviour). Similarly, a function opens a file may need to report an error if the file cannot be found. Exceptions provide a mechanism in C++ for functions to report errors to the client code.

Any concrete C++ class can be used as an exception, though typically exception classes are created explicitly to represent errors. Thus, for the example (1.40) we may wish to create a