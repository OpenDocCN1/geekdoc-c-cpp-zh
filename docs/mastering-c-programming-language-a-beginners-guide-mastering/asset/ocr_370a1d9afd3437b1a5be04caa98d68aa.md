```
void Func();
void Func() const;
void Func() volatile;
};
```

See this pointer for additional information on changing the type of “this” pointer.

The main expression is a scope resolution operator (::) followed by a name. These names must be global names, not member names. The statement of the name determines the kind of expression. If the declaring name is a l-value (that is, it may appear on the left-hand side of an assignment expression), it’s an l-value. Even though a global name is concealed in the current scope, the scope-resolution operator permits it to be referenced.

The main expression is contained in parenthesis. Its type and value are the same as the unparenthesized expression’s type and value. If the unparenthesized expression is an l-value, it’s an l-value.

# The Following Are Some Examples of Primary Expressions

```
400 // literal
'd' // literal
this // a pointer to the class instance
::func // global function
::operator * // global operator
::B::C // global qualified name
( i + 3 ) // parenthesized exp
```

# Variadic Templates and Ellipsis

A variadic template is a class or function template that accepts an unlimited number of arguments. This method