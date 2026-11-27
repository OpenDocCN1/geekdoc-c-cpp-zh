```
virtual B& operator= (const B&);
};
struct D : B {
    virtual int operator= (int);
    virtual D& operator= (const B&);
};

D dobj1;
D dobj2;
B& bptr = &dobj1;
void f() {
    bptr->operator=(99);         // calls D::operator=(int)
    *bptr = 99;                  // ditto
    bptr->operator=(dobj2);      // calls D::operator=(const B&)
    *bptr = dobj2;               // ditto
    dobj1 = dobj2;               // calls implicitly-declared D::operator=(const D&)
}
— end example ] — end note ]
```

# 13.5.4 Function call [over.call]

1 operator() shall be a non-static member function with an arbitrary number of parameters. It can have default arguments. It implements the function call syntax
postfix-expression ( expression-list_opt )

where the postfix-expression evaluates to a class object and the possibly empty expression-list matches the parameter list of an operator() member function of the class. Thus, a call (xarg1, ... ) is interpreted as x.operator()(arg1, ...) for a class object x of type T if T::operator()(T1, T2, T3) exists and if the operator is selected as the best match function by the overload resolution mechanism (13.3.3).

# 13.5.5 Subscripting [over.sub]

1 operator[] shall be a non-static member function with exactly one parameter. It implements the subscripting syntax
postfix-expression [ expr-or-braced-init-list ]

Thus, a subscripting expression x[y] is interpreted as x.operator[](y) for a class object x of type T if T::operator[](T1) exists and if the operator is selected as the best match function by the overload resolution mechanism (13.3.3). [ Example:

```
struct X {
    Z operator[] (std::initializer_list<int>);
};
X x;
x[1,2,3] = 7;         // OK: meaning x.operator[] ({1,2,3})
int a[10];
a[{1,2,3}] = 7;       // error: built-in subscript operator
— end example ]
```

# 13.5.6 Class member access [over.ref]

1 operator-> shall be a non-static member function taking no parameters. It implements the class member access syntax that uses ->.
postfix-expression -> template_opt id-expression
postfix-expression -> pseudo-destructor-name