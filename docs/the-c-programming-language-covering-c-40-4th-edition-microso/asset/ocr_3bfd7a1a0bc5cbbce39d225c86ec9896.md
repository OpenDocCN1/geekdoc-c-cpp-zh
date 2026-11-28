# ## 13.1.3.1 Variance Safety

The occurrence of variance annotations in the type parameter list of a type restricts the places where types can occur within the type declaration.

A type T is output-unsafe if one of the following holds:

+   - T is a contravariant type parameter.
+   - T is an array type with an output-unsafe element type.
+   - T is an interface or delegate type S<X1, ..., Xn> constructed from a generic type S<X1, ..., Xn> where at least one A1 one of the following holds:
+     - X1 is covariant or invariant and A1 is output-unsafe.
+     - X1 is contravariant or invariant and A1 is input-safe.

A type T is input-unsafe if one of the following holds:

+   - T is a covariant type parameter.
+   - T is an array type with an input-unsafe element type.
+   - T is an interface or delegate type S<X1, ..., Xn> constructed from a generic type S<X1, ..., Xn> where at least one A1 one of the following holds:
+     - X1 is covariant or invariant and A1 is input-unsafe.
+     - X1 is contravariant or invariant and A1 is output-unsafe.

Intuitively, an output-unsafe type is prohibited in an output position, and an input-unsafe type is prohibited in an input position.

A type is output-safe if it is not output-unsafe, and input-safe if it is not input-unsafe.

# ## 13.1.3.2 Variance Conversion

The purpose of variance annotations is to provide for more lenient (but still type-safe) conversions to interface and delegate types. To this end, the definitions of implicit (§6.1) and explicit conversions (§6.2) make use of the notion of variance convertibility, which is defined as follows:

A type T<A1, ..., An> is variance convertible to a type T<B1, ..., Bn> if T is either an interface or a delegate type declared with the variant type parameters T<X1, ..., Xn>, and for each variant type parameter X1 one of the following holds:

+   - X1 is covariant and an implicit reference or identity conversion exists from A1 to B1.
+   - X1 is contravariant and an implicit reference or identity conversion exists from B1 to A1.
+   - X1 is invariant and an identity conversion exists from A1 to B1.