```
return 0;
}
```

In the above sample script, we store two different types of callable objects (a lambda and a regular function) in the same The program first stores the lambda add in the std::function and calls it to perform addition. Then, we switch the stored function to the regular multiply function and call it to perform multiplication.

# Functors with ‘std::function’

Functors, also known as function objects, are objects that can be called like functions. They achieve this by overloading the operator() in a class or struct. std::function can also store functors, providing another layer of flexibility.

Following is an example of how to use a functor with

```
#include

#include

// A functor (function object) that performs subtraction
```