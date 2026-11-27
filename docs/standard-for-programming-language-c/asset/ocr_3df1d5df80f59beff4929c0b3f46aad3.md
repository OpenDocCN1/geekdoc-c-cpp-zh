```
typedef char CA[5];
typedef const char CC;
CC arr1[5] = { 0 };
const CA arr2 = { 0 };
```

The type of both arr1 and arr2 is “array of 5 const char”, and the array type is considered to be const-qualified. — end example]

# 3.10 Lvalues and rvalues [basic.lval]

+   1 Expressions are categorized according to the taxonomy in Figure 1.

![](bbox=[0.38, 0.26, 0.62, 0.35])

Figure 1 — Expression category taxonomy

+   (1.1) — A _glvalue_ is an expression whose evaluation determines the identity of an object, bit-field, or function.

+   (1.2) — A _prvalue_ is an expression whose evaluation initializes an object or a bit-field, or computes the value of the operand of an operator, as specified by the context in which it appears.

+   (1.3) — An _xvalue_ is a glvalue that denotes an object or bit-field whose resources can be reused (usually because it is near the end of its lifetime). [ _Example_: Certain kinds of expressions involving rvalue references (8.3.2) yield xvalues, such as a call to a function whose return type is an rvalue reference or a cast to an rvalue reference type. — _end example_]

+   (1.4) — An _lvalue_ is a glvalue that is not an xvalue.

+   (1.5) — An _rvalue_ is a prvalue or an xvalue.

[_Note_: Historically, lvalues and rvalues were so-called because they could appear on the left- and right-hand side of an assignment (although this is no longer generally true); glvalues are “generalized” lvalues, prvalues are “pure” rvalues, and xvalues are “eXpiring” lvalues. Despite their names, these terms classify expressions, not values. — _end note_] Every expression belongs to exactly one of the fundamental classifications in this taxonomy: lvalue, xvalue, or prvalue. This property of an expression is called its _value category_. [ _Note_: The discussion of each built-in operator in Clause 5 indicates the category of the value it yields and the value categories of the operands it expects. For example, the built-in assignment operators expect that the left operand is an lvalue and that the right operand is a prvalue and yield an lvalue as the result. User-defined operators are functions, and the categories of values they expect and yield are determined by their parameter and return types. — _end note_]

+   2 The result of a prvalue is the value that the expression stores into its context. A prvalue whose result is the value _V_ is sometimes said to have or name the value _V_. The _result object_ of a prvalue is the object initialized by the prvalue; a prvalue that is used to compute the value of an operand of an operator or that has type _cv_ void has no result object. [ _Note_: Except when the prvalue is the operand of a _decltype-specifier_, a prvalue of class or array type always has a result object. For a discarded prvalue, a temporary object is materialized; see Clause 5. — _end note_] The result of a glvalue is the entity denoted by the expression.

+   3 [_Note_: Whenever a glvalue appears in a context where a prvalue is expected, the glvalue is converted to a prvalue; see 4.1, 4.2, and 4.3. An attempt to bind an rvalue reference to an lvalue is not such a context;