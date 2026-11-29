```
};
```

An argument list for an operator()() is evaluated and checked according to the usual argument-passing rules. Overloading the function call operator seems to be useful primarily for defining types that have only a single operation and for types for which one operation is predominant. The call operator is also known as the application operator.

The most obvious and also the most important, use of the () operator is to provide the usual function call syntax for objects that in some way behave like functions. An object that acts like a function is often called a function-like object or simply a function object (§3.4.3). Such function objects allow us to write code that takes nontrivial operations as parameters. In many cases, it is essential that function objects can hold data needed to perform their operation. For example, we can define a class with an operator()() that adds a stored value to its argument: class Add {

```
complex val;

public:

Add(complex c) :val{c} { }

// save a value

Add(double r, double i) :val{{r,i}} { }

ptg10564057

void operator()(complex& c) const { c += val; }

// add a value to argument

};
```

An object of class Add is initialized with a complex number, and when invoked using (), it adds that number to its argument. For example:

```
void h(vector<complex>& vec, list<complex>& lst, complex z)
```