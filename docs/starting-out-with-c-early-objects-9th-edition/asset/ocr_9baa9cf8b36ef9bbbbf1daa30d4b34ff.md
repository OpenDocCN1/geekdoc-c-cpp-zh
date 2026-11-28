```
public:
    Weird(int v)
    {value = v; }
    void operator=(const Weird &right)
    { cout << right.value << endl; }
};
```

Although the operator= function overloads the assignment operator, the function doesn't perform an assignment. All the overloaded operator does is display the contents of right.value. Consider the following program segment:

```
Weird a(5), b(10);
a = b;
```

Although the statement a = b looks like an assignment statement, it actually causes the contents of b's value member to be displayed on the screen:

10

Another operator overloading issue is that you cannot change the number of operands taken by an operator. The = symbol must always be a binary operator. Likewise, ++ and -- must always be unary operators.

The last issue is that although you may overload most of the C++ operators, you cannot overload all of them. Table 11-1 shows all of the C++ operators that may be overloaded.

> NOTE: Some of the operators in Table 11-1 are beyond the scope of this book and are not covered.

| + | - | * | / | % | ^ | & | | ~ | ! | = | < |
| > | += | -= | *= | /= | %= | ^= | &= | |= | << | >> | >>= |
| <<= | == | != | <= | >= | && | || | ++ | -- | ->* | , | -> |
| [] | () | new | delete | | | | | | | | |

The only operators that cannot be overloaded are

?: . .* :: sizeof

# Approaches to Operator Overloading

There are two approaches you can take to overload an operator:

+   1. Make the overloaded operator a member function of the class. This allows the operator function access to private members of the class. It also allows the function to use the implicit this pointer parameter to access the calling object.

+   2. Make the overloaded member function a separate, stand-alone function. When overloaded in this manner, the operator function must be declared a friend of the class to have access to the private members of the class.