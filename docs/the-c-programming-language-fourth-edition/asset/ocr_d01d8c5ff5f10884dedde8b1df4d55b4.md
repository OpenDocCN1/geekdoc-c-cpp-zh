The range- for loop works for this because Map defined begin() and end(), just as is done for the standard-library map.

# 7.7.2 Rvalue References

The basic idea of having more than one kind of reference is to support different uses of objects:

+   - A non-const lvalue reference refers to an object, to which the user of the reference can write.

+   - A const lvalue reference refers to a constant, which is immutable from the point of view of the user of the reference.

+   - An rvalue reference refers to a temporary object, which the user of the reference can (and typically will) modify, assuming that the object will never be used again.

ptg10564057

We want to know if a reference refers to a temporary, because if it does, we can sometimes turn an expensive copy operation into a cheap move operation (§3.3.2, §17.1, §17.5.2). An object (such as a string or a list) that is represented by a small descriptor pointing to a potentially huge amount of information can be simply and cheaply moved if we know that the source isn't going to be used again. The classic example is a return value where the compiler knows that a local variable returned will never again be used (§3.3.2).

An rvalue reference can bind to an rvalue, but not to an lvalue. In that, an rvalue reference is exactly opposite to an lvalue reference. For example:

```
string var {"Cambridge"};
```