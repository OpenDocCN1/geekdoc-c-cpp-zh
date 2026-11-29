# Run-Time Type Information

# Chapter 22

derived class; §22.2). The equivalent ambiguity for virtual bases occurs when upcasting (that is, toward a base), but such ambiguities are caught at compile time.

# 22.2.3 static_cast and dynamic_cast

A dynamic_cast can cast from a polymorphic virtual base class to a derived class or a sibling class (§22.2.1). A static_cast (§11.5.2) does not examine the object it casts from, so it cannot: void g(Radio& r)

```
{
Receiver* prec = &r;
// Receiver is an ordinary base of Radio
Radio* pr = static_cast<Radio*>(prec); // OK, unchecked pr =
dynamic_cast<Radio*>(prec); // OK, run-time checked Storable* ps =
&r;
// Storable is a virtual base of Radio
pr = static_cast<Radio*>(ps); // error : cannot cast from virtual base pr =
dynamic_cast<Radio*>(ps); // OK, run-time checked
}
```

The dynamic_cast requires a polymorphic operand because there is no information stored in a nonpolymorphic object that can be used to find the objects for which it represents a base. In particular, an object of a type with layout constraints determined by some other language – such as Fortran or C – may be used as a virtual base class. For objects of such types, only static type information will be available. However, the information needed