A move operation is applied when an rvalue reference is used as an initializer or as the right-hand side of an assignment.

# A Tour of C++: Abstraction Mechanisms

# Chapter 3

After a move, a moved-from object should be in a state that allows a destructor to be run. Typically, we should also allow assignment to a moved-from object (§17.5, §17.6.2).

Where the programmer knows that a value will not be used again, but the compiler can't be expected to be smart enough to figure that out, the programmer can be specific: Vector f()

```
{
Vector x(1000);
Vector y(1000);
Vector z(1000);
// ...
z = x;
// we get a copy
y = std::move(x); // we get a move
// ...
return z;
// we get a move
```