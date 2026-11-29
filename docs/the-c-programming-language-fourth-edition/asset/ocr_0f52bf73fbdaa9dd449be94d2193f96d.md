```
Ival_slider* pi1 = p;

// OK

Ival_slider* pi2 = dynamic_cast<Ival_slider*>(p); // OK

BBSlider* pbb1 = p;

// error : BBSlider is a protected base

BBSlider* pbb2 = dynamic_cast<BBSlider*>(p); // OK: pbb2 becomes
nullptr

}
```

This (the upcast) is the uninteresting case. However, it is reassuring to know that dynamic_cast ptg10564057

doesn't allow accidental violation of the protection of private and protected base classes. Since a dynamic_cast used as an upcast is exactly like a simple assignment, it implies no overhead and is sensitive to its lexical context.

The purpose of dynamic_cast is to deal with the case in which the correctness of the conversion cannot be determined by the compiler. In that case, dynamic_cast<T*>(p) looks at the object pointed to by p (if any). If that object is of class T or has a unique base class of type T, then dynamic_cast returns a pointer of type T* to that object; otherwise, nullptr is returned. If the value of p is nullptr, dynamic_cast<T*>(p) returns nullptr. Note the requirement that the conversion must be to a uniquely identified object. It is possible to construct examples where the conversion fails and nullptr is returned because the object pointed to by p has more than one subobject representing bases of type T (§22.2).

A dynamic_cast requires a pointer or a reference to a polymorphic type in order to do a downcast or a crosscast. For example: