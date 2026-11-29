The value of b would have become true and the value of x would have become 1 or 2 (depending on whether q was valid or not).

# 546 Operator Overloading

# Chapter 18

# 18.4.3 Ambiguities

An assignment of a value of type V to an object of class X is legal if there is an assignment operator X::operator=(Z) so that V is Z or there is a unique conversion of V to Z. Initialization is treated equally.

In some cases, a value of the desired type can be constructed by repeated use of constructors or conversion operators. This must be handled by explicit conversions; only one level of user-defined implicit conversion is legal. In some cases, a value of the desired type can be constructed in more than one way; such cases are illegal. For example:

```
class X { /* ... */ X(int); X(const char*); };
class Y { /* ... */ Y(int); };
class Z { /* ... */ Z(X); };

X f(X);
Y f(Y);
Z g(Z);

void k1()
{
f(1); // error : ambiguous f(X(1)) or f(Y(1))?
f(X{1}); // OK
```