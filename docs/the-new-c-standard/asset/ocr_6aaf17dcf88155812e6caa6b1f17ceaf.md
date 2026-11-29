744  **6.3.2.3 Pointers**

# Example

```
```
1	exttt{\hfill extern int ei;}
2\hfill extern unsigned char euc;

4\hfill void f(void \hfill sp)
5\hfill {
6\hfill (\hfill char \hfill p) ++;
7\hfill }

9\hfill void q(void)
10\hfill {
11\hfill unsigned char \hfill p\_uc \hfill \hfill euc;
12\hfill int \hfill p\_i \hfill \hfill ei;

14\hfill f(p\_uc);
15\hfill f(void \hfill p\_uc);
16\hfill
17\hfill f(p\_i);
18\hfill f((void \hfill) p\_i);
19\hfill }
```
```

A pointer to any incomplete or object type may be converted to a pointer to **void** and back again;

# Commentary

This is actually a requirement on the implementation that is worded as a permission for the language user. It implies that any pointer can be converted to pointer to **void** without loss of information about which (storage location) is being referred to. There is no requirement that the two pointer representations be the same (except for character types), only that the converted original can be converted back to a value that compares equal to the original (see next C sentence). This sentence is a special case of wording given elsewhere, except that here there are no alignment restrictions.

The purpose of this requirement is to support the passing of different types of pointers as function arguments, allowing a single function to handle multiple types rather than requiring multiple functions each handling a single type. This single function is passed sufficient information to enable it to interpret the pointed-to object in a meaningful way, or at least pass the pointer on to another function that does. Using a union type would be less flexible, since a new member would have to be added to the union type every time a new pointer type was passed to that function (which would be impossible to do in the interface to a third-party library).

# **C++**

> Except that converting an rvalue of type “pointer to T1” to the type “pointer to T2” (where T1 and T2 are object types and where the alignment requirements of T2 are no stricter than those of T1) and back to its original type yields the original pointer value, the result of such a pointer conversion is unspecified.

The C++ wording is more general than that for C. A pointer can be converted to any pointer type and back again, delivering the original value, provided the relative alignments are no stricter.

Source developed using a C++ translator may make use of pointer conversion sequences that are not required to be supported by a C translator.

# **Coding Guidelines**

Developers who want to convert a pointer-to-X into a pointer-to Y usually do so directly, using a single cast. A conversion path that goes via pointer to **void** is not seen as providing a more reliable result (it doesn’t) or a more *type correct* way of doing things (it isn’t).