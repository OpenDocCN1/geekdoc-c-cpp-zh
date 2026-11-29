The value of such checking and type conversion should not be
underestimated.

A function declaration may contain argument names. This can be a help to
the reader of a program, but unless the declaration is also a function
definition, the compiler simply ignores such names. As a return type, void
means that the function does not return a value (§6.2.7).

The type of a function consists of the return type and the argument types.
For class member functions (§2.3.2, §16.2), the name of the class is also
part of the function type. For example: double f(int i, const Info&);

```
// type: double(int,const Info&)
```

```
char& String::operator[](int);
```

```
// type: char& String::(int)
```

# 12.1.1 Why Functions?

There is a long and disreputable tradition of writing very long functions –
hundreds of lines long. I once encountered a single (handwritten) function
with more than 32,768 lines of code. Writers of such functions seem to fail
to appreciate one of the primary purposes of functions: to break up
complicated computations into meaningful chunks and name them. We
want our code to be comprehensible, because that is the first step on the
way to maintainability. The first step to comprehensi-bility is to break
computational tasks into comprehensible chunks (represented as functions
and classes) and name those. Such functions then provide the basic
vocabulary of computation, just as the types (built-in and user-defined)
provide the basic vocabulary of data. The C++ standard algorithms (e.g.,
find, sort, and iota) provide a good start (Chapter 32). Next, we can
compose functions representing common or specialized tasks into larger
computations.

The number of errors in code correlates strongly with the amount of code
and the complexity of the code. Both problems can be addressed by using
more and shorter functions. Using a function ptg10564057