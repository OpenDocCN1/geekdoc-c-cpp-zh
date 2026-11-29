
Many of the most obvious uses of operator overloading are for numeric types. However, the usefulness of user-defined operators is not restricted to numeric types. For example, the design of general and abstract interfaces often leads to the use of operators such as `->`, `[]`, and `()`.

## 18.2 Operator Functions

Functions defining meanings for the following operators (§10.3) can be declared:

```
+ - * / % ^ &
| ~ ! = < > << >>
== != <= >= && ||
+= -= *= /= %= ^= &=
<<= >>= ++ --
->* -> () new [] delete[]
delete
```

The following operators cannot be defined by a user:

- :: scope resolution (§6.3.4, §16.2.12)
- . member selection (§8.2)
- .* member selection through pointer to member (§20.6)

They take a name, rather than a value, as their second operand and provide the primary means of referring to members. Allowing them to be overloaded would lead to subtleties [Stroustrup,1994].

The named “operators” cannot be overloaded because they report fundamental facts about their operands:

- sizeof size of object (§6.2.8)
- alignof alignment of object (§6.2.9)
- typeid type_info of an object (§22.5)

Finally, the ternary conditional expression operator cannot be overloaded (for no particularly fundamental reason):

- ?: conditional evaluation (§9.4.1)

In addition, user-defined literals (§19.2.6) are defined by using the `operator“”` notation. This is a kind of syntactic subfeature because there is no operator called `“”`. Similarly, `operator T()` defines a conversion to a type `T` (§18.4).

It is not possible to define new operator tokens, but you can use the function call notation when this set of operators is adequate. For example, use `pow()`, not `**`. These restrictions may seem Draconian, but more flexible rules can easily lead to ambiguities. For example, defining an operator `**` to mean exponentiation may seem an obvious and easy task, but think again. Should `**` bind to the left (as in Fortran) or to the right (as in Algol)? Should the expression `a**p` be interpreted as `a*(p)` or as `(a)*(p)`? There are solutions to all such technical questions. However, it is most uncertain if applying subtle technical rules will lead to more readable and maintainable code. If in doubt, use a named function.

The name of an operator function is the keyword `operator` followed by the operator itself, for example, `operator<`. An operator function is declared and can be called like any other function. A use of the operator is only a shorthand for an explicit call of the operator function. For example:

```
void f(complex a, complex b)
{
    complex c = a + b;     // shorthand
    complex d = a.operator+(b); // explicit call
}
```

Given the previous definition of complex, the two initializers are synonymous.

### 18.2.1 Binary and Unary Operators

A binary operator can be defined by either a non-static member function taking one argument or a nonmember function taking two arguments. For any binary operator @, a@b can be interpreted as either a.operator@(b) or operator@(a,b). If both are defined, overload resolution (§12.3) determines which, if any, interpretation is used. For example:

```
class X {
public:
    void operator+(int);
    X(int);
};
```

```
void operator+(X& X);
void operator+(X,double);
```

```
void f(X a)
{
    a+1;     // a.operator+(1)
    1+a;     // operator+((X)1,a)
    a+1.0;   // ::operator+(a,1.0)
}
```

A unary operator, whether prefix or postfix, can be defined by either a non-static member function taking no arguments or a nonmember function taking one argument. For any prefix unary operator @, @a can be interpreted as either a.operator@() or operator@(a). If both are defined, overload resolution (§12.3) determines which, if any, interpretation is used. For any postfix unary operator @, a@ can be interpreted as either a.operator@(int) or operator@(a,int). This is explained further in §19.2.4. If both are defined, overload resolution (§12.3) determines which, if any, interpretation is used. An operator can be declared only for the syntax defined for it in the grammar (§iso.A). For example, a user cannot define a unary % or a ternary +. Consider:

```
class X {
public:        // members (with implicit this pointer):
    X operator&();    // prefix unary & (address of)
    X operator&(X);   // binary & (and)
    X operator++(int); // postfix increment (see §19.2.4)
    X operator+(X& X); // error: ternary
    X operator/();    // error: unary /
};
```

```
// nonmember functions :

X operator-(X);             // prefix unary minus
X operator-(X,X);           // binary minus
X operator--(X&,int);       // postfix decrement
X operator--();             // error: no operand
X operator-(X,X,X);         // error: ternary
X operator%(X);             // error: unary %
```

Operator [] is described in §19.2.1, operator () in §19.2.2, operator ++ and -- in §19.2.4, and the allocation and deallocation operators in §11.2.4 and §19.2.5.

The operators operator++ (§18.2.2), operator[](§19.2.1), operator()(§19.2.2), and operator-> (§19.2.3) must be non-static member functions.

The default meaning of &&, ||, and , (comma) involves sequencing: the first operand is evaluated before the second (and for && and || the second operand is not always evaluated). This special rule does not hold for user-defined versions of &&, ||, and , (comma); instead these operators are treated exactly like other binary operators.

### 18.2.2 Predefined Meanings for Operators

The meanings of some built-in operators are defined to be equivalent to some combination of other operators on the same arguments. For example, if a is an int, ++a means a+=1, which in turn means a=a+1. Such relations do not hold for user-defined operators unless the user defines them to. For example, a compiler will not generate a definition of Z::operator+=( ) from the definitions of Z::operator+( ) and Z::operator=().

The operators = (assignment), & (address-of), and , (sequencing; §10.3.2) have predefined meanings when applied to class objects. These predefined meanings can be eliminated ("deleted"; §17.6.4):

```
class X {
public:
    // ...
    void operator=(const X&) = delete;
    void operator()() = delete;
    void operator,(const X&) = delete;
    // ...
};

void f(X a, X b)
{
    a = b;    // error: no operator=()
    &a;       // error: no operator&()
    a,b;      // error: no operator,()
}
```

Alternatively, they can be given new meanings by suitable definitions.

### 18.2.3 Operators and User-Defined Types

An operator function must either be a member or take at least one argument of a user-defined type (functions redefining the new and delete operators need not). This rule ensures that a user cannot change the meaning of an expression unless the expression contains an object of a user-defined type. In particular, it is not possible to define an operator function that operates exclusively on pointers. This ensures that C++ is extensible but not mutable (with the exception of operators =, &, and , for class objects).

An operator function intended to accept a built-in type (§6.2.1) as its first operand cannot be a member function. For example, consider adding a complex variable aa to the integer 2: 2+aa can, with a suitably declared member function, be interpreted as aa.operator+(2), but 2+aa cannot because there is no class int for which to define + to mean 2.operator+(aa). Even if there were, two different member functions would be needed to cope with 2+aa and aa+2. Because the compiler does not know the meaning of a user-defined +, it cannot assume that the operator is commutative and so interpret 2+aa as aa+2. This example is trivially handled using one or more nonmember functions (§18.3.2, §19.4).

Enumerations are user-defined types so that we can define operators for them. For example:

```
enum Day { sun, mon, tue, wed, thu, fri, sat };
Day& operator++(Day& d)
{
    return d = (sat==d) ? sun : static_cast<Day>(d+1);
}
```

Every expression is checked for ambiguities. Where a user-defined operator provides a possible interpretation, the expression is checked according to the overload resolution rules in §12.3.

### 18.2.4 Passing Objects

When we define an operator, we typically want to provide a conventional notation, for example, a+=bc. Consequently, we have limited choices of how to pass arguments to the operator function and how it returns its value. For example, we cannot require pointer arguments and expect programmers to use the address of operator or return a pointer and expect the user to dereference it: *a+=b+c is not acceptable.

For arguments, we have two main choices (§12.2):

- Pass-by-value
- Pass-by-reference

For small objects, say, one to four words, call-by-value is typically a viable alternative and often the one that gives the best performance. However, performance of argument passing and use depends on machine architecture, compiler interface conventions (Application Binary Interfaces, ABIs), and the number of times an argument is accessed (it almost always is faster to access an argument passed by value than one passed by reference). For example, assume that a Point is represented as a pair of ints:

```
void Point::operator+=(Point delta); // pass-by-value
```
