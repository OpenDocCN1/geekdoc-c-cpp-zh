```
B* pb = new (p) D1;
pb->mutate();
&pb; // OK: pb points to valid memory
void* q = pb; // OK: pb points to valid memory
pb->~f(); // undefined behavior, lifetime of *pb has ended
}
— end example]
```

6 Similarly, before the lifetime of an object has started but after the storage which the object will occupy has been allocated or, after the lifetime of an object has ended and before the storage which the object occupied is reused or released, any glvalue that refers to the original object may be used but only in limited ways. For an object under construction or destruction, see 12.7. Otherwise, such a glvalue refers to allocated storage (3.7.4.2), and using the properties of the glvalue that do not depend on its value is well-defined. The program has undefined behavior if:

+   - an lvalue-to-rvalue conversion (4.1) is applied to such a glvalue,
+   - the glvalue is used to access a non-static data member or call a non-static member function of the object, or
+   - the glvalue is implicitly converted (4.10) to a reference to a base class type, or
+   - the glvalue is used as the operand of a static_cast (5.2.9) except when the conversion is ultimately to cv char& or cv unsigned char&, or
+   - the glvalue is used as the operand of a dynamic_cast (5.2.7) or as the operand of typeid.

7 If, after the lifetime of an object has ended and before the storage which the object occupied is reused or released, a new object is created at the storage location which the original object occupied, a pointer that pointed to the original object, a reference that referred to the original object, or the name of the original object will automatically refer to the new object and, once the lifetime of the new object has started, can be used to manipulate the new object, if:

+   - the storage for the new object exactly overlays the storage location which the original object occupied, and
+   - the new object is of the same type as the original object (ignoring the top-level cv-qualifiers), and
+   - the type of the original object is not const-qualified, and, if a class type, does not contain any non-static data member whose type is const-qualified or a reference type, and
+   - the original object was a most derived object (1.8) of type T and the new object is a most derived object of type T (that is, they are not base class subobjects). [Example:

```
struct C {
int i;
void f();
const C& operator=( const C& );
};

const C& C::operator=( const C& other ) {
if ( this == &other ) {
this->~C(); // lifetime of *this ends
new (this) C(other); // new object of type C created
f(); // well-defined
}
return *this;
}
```

# § 3.8