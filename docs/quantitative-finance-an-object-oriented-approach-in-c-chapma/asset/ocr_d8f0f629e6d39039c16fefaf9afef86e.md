is explicitly constructed from an instance of the same class (as for example Matrix C in (1.16)).

The implementation of the copy constructor and Matrix assignment operator is given in Listing 1.6. Note that the assignment operator is defined to return a reference to a Matrix. Specifically, the return statement reads

```
return *this; (1.19)
```

this is a pointer to the current instance of the class, thus the expression (1.17) returns a reference to the instance C of the class Matrix. This is consistent with the behaviour of the assignment operator on built-in types as described in Section 1.2.1. The assignment operator also uses the pointer this to check for self-assignment (i.e. whether the objects on either side of the assignment operator *= are identical), in which case no action needs to be taken.

Additional member functions may be added to broaden the available functionality of the class Matrix. For example, we may define a member function

```
Matrix transpose() const; (1.20)
```

to create a transpose of a matrix. Member functions are called using the operator . (dot). Thus

```
Matrix A(3,2); (1.21)
```

will create a Matrix with 3 rows and 2 columns. Subsequently,

```
Matrix A_T = A.transpose(); (1.22)
```

will set A_T to the transpose of A. Member functions can also be accessed using the operator -> on pointers to classes, e.g.

```
Matrix* p = &A;
Matrix A_T = p->transpose(); (1.23)
```

# 1.3.2 Composition and inheritance

Classes are meant to represent conceptual units in the problem domain. Thus we may define classes to represent mathematical concepts such as matrices or probability distributions, or financial objects such as assets or a term structure of interest rates. Semantically, the most basic relationships between objects at different levels of abstraction can be expressed in terms of “has a” or “is a”. For example, a matrix has a certain number of rows and an option has an underlying asset, while the identity matrix is a matrix and a down-and-out call option is an option. In C++, “has a” relationships are typically represented by composition, i.e. if object X “has an” object Y, Y is a data member of X. In the Matrix implementation of the previous section, the number of rows was a data member of the class Matrix. Any defined type, including user-defined classes, can be used as data members of a class.

If a class contains user-defined types as data members, care must be taken to ensure that instances of the class are constructed properly. If a default constructor (a constructor which does not take any arguments) has been defined for each such data member, this is not an issue: The default constructor