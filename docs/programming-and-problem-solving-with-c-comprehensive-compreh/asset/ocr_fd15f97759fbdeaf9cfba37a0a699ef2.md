most appropriate to your needs. Apply the usual testing strategies we have outlined in previous chapters for algorithms and classes. After all errors have been noted and corrected, convert the function or class into a templatized form, and continue testing by supplying different data types as template arguments.

Another approach is to begin with the templatized class, but specialize it initially to a type that you are confident is correct, such as int or string. It can be very frustrating to try to find a bug in a template when it is actually in a class that is specified in its type argument. Once you are confident that the template works for this type, you should test it for a range of classes that you anticipate using with it.

A program that handles exceptions must be tested to ensure that the exceptions are generated appropriately and then handled properly. Test cases must be included to cause exceptions to be thrown and to specify the expected results from handling them.

The Problem-Solving Case Study program has three exceptions:

+   1. More than two people are assigned to a row.
+   2. The loaded plan is too heavy to take off.
+   3. The center of gravity is outside the acceptable limits.

At least four runs would be required to test these three cases: (1) Three people would be assigned to a row; (2) the plane would be too heavy; (3) the center of gravity would be too low; and (4) the center of gravity would be too high. You are asked to create test data that would support these four cases in the Case Study Follow-Up exercises.

# Testing and Debugging Hints

+   1. When declaring a template parameter, as in

```
template<class ItemType>
```

remember to use the word class (or typename). However, the template argument used when instantiating a template is not required to be the name of a C++ class. Any data type, built in or user defined, is allowed.

+   2. In the restricted form discussed in this book, template arguments are data type names, not variable names or expressions.

+   3. Template functions are usually called with implicit template arguments, but template classes must use explicit template arguments.