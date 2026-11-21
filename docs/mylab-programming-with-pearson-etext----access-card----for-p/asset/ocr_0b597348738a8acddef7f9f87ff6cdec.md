# # PITFALL Not Using Virtual Member Functions

In order to get the benefit of the extended type compatibility we discussed earlier, you must use virtual member functions. For example, suppose we had not used member functions in the example in Display 15.13. Suppose that in place of

```
ppet->print();
```

we had used the following:

```
cout << " name: " << ppet->name
     << " breed: " << ppet->breed << endl;
```

This code would have precipitated an error message. The reason for this is that the expression

```
*ppet
```

has its type determined by the pointer type of ppet. It is a pointer type for the type Pet, and the type Pet has no field named breed.

But print() was declared virtual by the base class, Pet. So, when the compiler sees the call

```
ppet->print();
```

it checks the virtual table for classes Pet and Dog and sees that ppet points to an object of type Dog. It therefore uses the code generated for

```
Dog::print(),
```

rather than the code for

```
Pet::print().
```

Object-oriented programming with dynamic variables is a very different way of viewing programming. This can all be bewildering at first. It will help if you keep two simple rules in mind:

+   1. If the domain type of the pointer p_ancestor is a base class for the domain type of the pointer p_descendant, then the following assignment of pointers is allowed:

```
p_ancestor = p_descendant;
```

Moreover, none of the data members or member functions of the dynamic variable being pointed to by p_descendant will be lost.

+   2. Although all the extra fields of the dynamic variable are there, you will need virtual member functions to access them.