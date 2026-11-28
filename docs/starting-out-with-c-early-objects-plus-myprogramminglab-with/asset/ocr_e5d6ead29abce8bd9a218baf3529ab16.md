# Program 11-1 (continued)

```
// Print the addresses of the two objects
cout << "Addresses of objects are " << sobj1
     << " and " << sobj2 << endl;

// Print the addresses and values from within
// the member function
obj1.printAddressAndValue();
obj2.printAddressAndValue();

return 0;
}
```

# Program Output

Addresses of objects are 0x241ff5c and 0x241fff58
The object at address 0x241ff5c has value 10
The object at address 0x241ff58 has value 20

As an example of a common use of the this pointer, consider the member function

```
void Example::setValue(int a)
{
    x = a;
}
```

It is natural to name the parameter to be used to set the value of the member x using an identifier that makes its connection to x explicit, perhaps xValue or even x itself. However, a formal parameter of a member function with the same identifier as a member of the class will hide the class member, making it inaccessible inside the function. The this pointer can be used to qualify the name of the class member and make it visible again. Here is the setValue member function rewritten in this manner:

```
void Example::setValue(int x)
{
    this->x = x;
}
```

Recall from Chapter 10 that the notation this->x is equivalent to (*this).x.

# Constant Member Functions

A parameter that is passed to a function by reference or through a pointer may be modified by that function. The const key word is used with a parameter to prevent the called function from modifying it. For example, a function declared as

```
void fun(const string *str);
```

takes a pointer to a string object as a parameter, but will not be able to modify the object. There is a similar mechanism that can be used to protect the implicit parameter *this from being modified by a member function. When placed right after the parameter list in the definition of a member function, the const key word serves as an indication to the compiler that the member function should not be allowed to modify its object. If the member function is defined outside the class, both the in-class declaration and the definition must have the const. Here is an example